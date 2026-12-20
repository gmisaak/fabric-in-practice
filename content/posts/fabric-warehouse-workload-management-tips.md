---
title: "Fabric Warehouse Workload Management: 9 Tips, from SQL Pools to Capacity"
date: 2026-12-21T00:00:00+01:00
draft: false
description: "Practical tips for workload and capacity management in Fabric Warehouse and SQL analytics endpoint: how to split the compute with custom SQL pools, find the query that blocks the others, and protect the capacity behind it."
tags: ["Microsoft Fabric", "Fabric Warehouse", "Capacity", "Workload Management", "Monitoring", "T-SQL"]
series: ["Fabric Warehouse in Practice"]
---

*Fabric Warehouse in Practice #2*

Workload management is a topic for every larger data platform. Nightly loads, morning report refreshes and analysts' ad-hoc queries all compete for the same compute, and they're not equally important. If you don't decide who goes first, the heaviest query decides for you.

In Synapse, resource classes gave each query a fixed share of memory and concurrency. On SQL Server, Resource Governor lets you cap a workload or even a single request. Either way, the ceiling was the compute you paid for. Fabric Warehouse and the SQL analytics endpoint work the other way round: the engine sizes every query itself, can burst beyond your capacity, and there's no way to cap a single query. That's great for performance, but it also means one query can take a lot. I've seen a single Power BI refresh, running **a series of very heavy queries**, burn a significant share of a capacity.

Custom SQL pools are the obvious answer, and the docs explain how to set them up. What you only learn in practice is how they behave with real workloads: which application names really show up, why a 20% pool can use far more than 20% of your capacity, and what to do when a pool gets stuck.

So these tips start inside the Warehouse and work their way out: from SQL pools and single queries to workspaces and the capacity behind them.

## SQL pools

### 1. Choose how to split the compute

You have three options:

- **Leave the default.** Fabric splits compute **50/50 between `SELECT` and everything else** ([docs](https://learn.microsoft.com/en-us/fabric/data-warehouse/workload-management)), with nothing to configure.
- **Keep the split by statement type, but set your own percentages** with [custom SQL pools](https://learn.microsoft.com/en-us/fabric/data-warehouse/custom-sql-pools). Simple and robust, if all you need is to protect reads from loads or the other way round.
- **Split by application name** into pools of your own.

Both custom options are set per workspace and apply to its warehouses and SQL analytics endpoints alike. On a larger platform, the third one usually pays off. A report refresh and an analyst's ad-hoc query are both `SELECT`s, but at 7 a.m. they don't matter equally. A typical setup could look like this:

| Pool | What lands there | Application name |
|---|---|---|
| **Loads** | Pipelines, Python loaders | `Data Integration-*`, `python3.*` |
| **Reporting** | Power BI | `Mashup Engine*`, `PowerBIPremium-*` |
| **Everything else** (default) | Analysts, SSMS, ad-hoc queries | no match needed |

The catch is in the names. This is what typically shows up in query insights:

- **Pipelines** show up as `Data Integration-<GUID>`. Microsoft's [sample regex](https://learn.microsoft.com/en-us/fabric/data-warehouse/configure-custom-sql-pools-api) expects `Data Integration-to<GUID>`, so it wouldn't match them.
- **Python** has several names: `python3.x`, `Python` and `MSSQL-Python`, the default of Microsoft's newer driver. An automated job can easily end up among ad-hoc users. Give your loaders their own name (`APP=...` in the ODBC connection string).
- **`Mashup Engine*`** covers more than reports. Import refreshes are `Mashup Engine (PowerBIPremium-Import)`, and Dataflow Gen2 shows up as `Mashup Engine (TridentDataflowNative)`.

Two rules from the docs: only the **first regex** in the list is evaluated, and a request that matches more than one pool goes to a **random** one.

There's no classifier by user or group. If anyone from the Fabric team is reading: assigning pools by **Microsoft Entra group** would avoid most of the traps above.

Check where your own queries end up:

```sql
SELECT program_name, sql_pool_name,
       COUNT(*)                   AS query_count,
       SUM(allocated_cpu_time_ms) AS total_cpu_ms
FROM queryinsights.exec_requests_history
WHERE sql_pool_name <> ''          -- metadata and other light queries don't use a pool
GROUP BY program_name, sql_pool_name
ORDER BY total_cpu_ms DESC;
```

### 2. Change the split during the day

One split rarely fits the whole day. A split that changes during the day could look like this:

- **Night:** most of the compute goes to the loads.
- **Early morning:** the priority moves to Power BI refreshes.
- **Working hours:** a more balanced split that leaves room for analysts and their ad-hoc queries.

In practice, this is one of the most useful things about custom SQL pools. A small scheduled pipeline can switch the profiles through the REST API:

```
PATCH https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/warehouses/sqlPoolsConfiguration?beta=true
```

A night profile could look like this (**example values**, not a recommendation):

```json
{
  "customSQLPoolsEnabled": true,
  "customSQLPools": [
    {
      "name": "Loads", "isDefault": false,
      "maxResourcePercentage": 70, "optimizeForReads": false,
      "classifier": { "type": "Application Name Regex",
                      "value": ["^(Data Integration-.*|python3\\..*)"] }
    },
    {
      "name": "Reporting", "isDefault": false,
      "maxResourcePercentage": 20, "optimizeForReads": true,
      "classifier": { "type": "Application Name Regex",
                      "value": ["^(Mashup Engine.*|PowerBIPremium-.*)$"] }
    },
    { "name": "Everything else", "isDefault": true,
      "maxResourcePercentage": 10, "optimizeForReads": false }
  ]
}
```

⚠️ **Keep the same pools in every profile and change only the percentages.** Resizing a pool is safe, but if you remove one while a query is running in it, the query fails ([docs](https://learn.microsoft.com/en-us/fabric/data-warehouse/custom-sql-pools#limitations)).

### 3. A small pool isn't as small as it looks

If you come from Synapse, 20% sounds like a fifth of what you pay for. In Fabric, it's a fifth of what the Warehouse can **burst** to. On most SKUs, that's up to 12× the baseline ([docs](https://learn.microsoft.com/en-us/fabric/data-warehouse/burstable-capacity)), so even a 20% pool can briefly use **more than twice what you pay for**. You're borrowing it from the next 24 hours (more on that in the capacity section).

In practice, one bad user query can noticeably raise utilization for a whole day. Power BI retrying a query after a timeout, or a user rerunning a slow query while debugging it, can pay for the same mistake several times.

Keeping the **total of all pools below 100%** works as a brake on the whole Warehouse. Microsoft suggests it when high consumption leads to throttling.

## Queries

### 4. A pool is stuck? Start with its longest-running query

First, find the pool that can't keep up. `queryinsights.sql_pool_insights` flags a pool once the pressure has lasted at least a minute ([docs](https://learn.microsoft.com/en-us/sql/relational-databases/system-views/queryinsights-sql-pool-insights-transact-sql?view=fabric)):

```sql
SELECT sql_pool_name, [timestamp], max_resource_percentage, is_pool_under_pressure
FROM (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY sql_pool_name ORDER BY [timestamp] DESC) AS rn
    FROM queryinsights.sql_pool_insights
) AS p
WHERE rn = 1
ORDER BY is_pool_under_pressure DESC, sql_pool_name;
```

Then look at what's running. Unfortunately, `sys.dm_exec_requests` doesn't show the pool, but you know your classifiers, so you can add the **probable pool** yourself:

```sql
SELECT
    CASE                                    -- keep in sync with your classifiers
        WHEN s.program_name LIKE 'Data Integration-%'
          OR s.program_name LIKE 'python3.%'         THEN 'Loads'
        WHEN s.program_name LIKE 'Mashup Engine%'
          OR s.program_name LIKE 'PowerBIPremium-%'  THEN 'Reporting'
        ELSE 'Everything else'
    END AS probable_pool,
    r.session_id,
    s.login_name,
    s.program_name,
    r.start_time,
    r.total_elapsed_time / 1000 AS elapsed_sec,
    LEFT(t.text, 300)           AS query_text
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s
    ON r.session_id = s.session_id
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE r.session_id <> @@SPID
  AND s.is_user_process = 1                -- skip system sessions
  AND r.status NOT IN ('sleeping', 'background')
ORDER BY probable_pool, r.total_elapsed_time DESC;
```

Very often, you'll see a queue in the pool under pressure. In practice, it's usually the default pool, where users run ad-hoc queries nobody has tested. **In my experience, the longest-running query in that pool is the culprit in about 90% of cases.** Run `KILL <session_id>` and see whether the queue clears. Pools without pressure can be left alone, unless the whole capacity is running out.

This can also be automated: a job that watches the pool pressure and, if needed, kills long-running user queries. Limit it to the ad-hoc pool, so it never stops a load.

💡 Save both queries as views, and make sure the person on call is a **workspace Admin**. Nobody else can run `KILL` or see other users' queries ([docs](https://learn.microsoft.com/en-us/fabric/data-warehouse/monitor-using-dmv)).

### 5. Looking for the cause? Rank queries by CPU time

Killing a query only solves today's problem. To find what keeps costing you, use query insights, which keeps about 30 days of history ([docs](https://learn.microsoft.com/en-us/fabric/data-warehouse/query-insights)). Sort by **`allocated_cpu_time_ms`**, not by duration: a query can be slow because it's waiting, or fast because it runs very wide. CPU time isn't the same as capacity units (CUs), but the two correlate, so it's a good way to rank queries. For the actual CUs, use the Capacity Metrics app.

```sql
SELECT TOP 20
    distributed_statement_id,
    sql_pool_name,
    login_name,
    start_time,
    total_elapsed_time_ms,
    allocated_cpu_time_ms,
    data_scanned_remote_storage_mb,
    LEFT(command, 300) AS query_preview
FROM queryinsights.exec_requests_history
WHERE start_time >= DATEADD(DAY, -14, GETDATE())
ORDER BY allocated_cpu_time_ms DESC;
```

To find which queries caused a spike in the Capacity Metrics app, go by time, not by ID. The Operation Id in the app no longer matches `distributed_statement_id` ([docs](https://learn.microsoft.com/en-us/fabric/data-warehouse/how-to-observe-utilization)). Take the start and end of an expensive interval from the app, and look for queries with `start_time` before its end and `end_time` after its start.

You don't have to review every user and every query. It's enough to go down to that level when the Capacity Metrics app shows that utilization has gone up. Once you find the query, the usual basics that work on any database go a long way:

- **Filter early.** Reduce large tables before you join them, typically by date, and use incremental refresh in Power BI.
- **Select only the columns you need.** `SELECT *` can be costly.
- **Keep data types small.** Use the shortest `varchar` that fits, and the same type on both sides of a join.

For more, start with Microsoft's [performance guidelines](https://learn.microsoft.com/en-us/fabric/data-warehouse/guidelines-warehouse-performance).

## Workspaces

### 6. Separate what shouldn't compete

Throttling happens per capacity, so a separate capacity is the strongest isolation you can get. Workspaces are how you get there:

- **Environments on separate capacities.** With development and production apart, a runaway query in dev can't throttle production.
- **Data apart from engineering.** Keep the warehouse and lakehouse apart from notebooks and pipelines. It's mainly about permissions, but it also gives you more control over capacity: each workspace can get its own capacity, or its own surge protection settings.
- **Heavy users in their own workspace on their own capacity.** Complex, unpredictable queries, typically from data science, are the hardest to keep under control. To keep their reads off production, give them **OneLake shortcuts** to the warehouse tables, ideally with a **delegated identity** (in preview, [docs](https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcut-security#delegated-authentication)). Reads through a shortcut consume the **consumer's** capacity ([docs](https://learn.microsoft.com/en-us/fabric/onelake/onelake-capacity-consumption)). Moving heavy users out should get even easier with **Warehouse Clones**, which the [Fabric roadmap](https://roadmap.fabric.microsoft.com/?product=datawarehouse) plans as a public preview for Q1 2027: you'll be able to clone a warehouse into another workspace.

What's left in production still shares one capacity, and that capacity has a limit.

## Capacity

Most Warehouse operations are **background** operations, and Fabric spreads their cost over the **next 24 hours** ([docs](https://learn.microsoft.com/en-us/fabric/data-warehouse/compute-capacity-smoothing-throttling)). That's why a bad query can hurt you long after it has finished. Once too much of that future capacity is used up, Fabric throttles: first it delays interactive operations, then rejects them, and in the end it rejects everything, nightly loads included ([docs](https://learn.microsoft.com/en-us/fabric/enterprise/throttling)).

### 7. Watch the capacity daily and set an alert at 80–90%

The **Fabric Capacity Metrics app** shows which items and operations consume the most. Share it with the whole engineering team and look at it every day. That's how you notice a load that keeps growing.

For the days when nobody looks, set a **capacity notification** in the admin portal. It sends an e-mail when utilization crosses a threshold, and 80–90% still leaves time to react. The check runs about every 15 minutes, so it's an early warning, not a real-time trigger ([docs](https://learn.microsoft.com/en-us/fabric/admin/service-admin-premium-capacity-notifications)).

### 8. Scale when waiting is too risky

You don't need to scale at every spike. It makes sense when utilization gets close to 100% and leaving it there would be too risky. Stopping the expensive query isn't enough at that point, because what it has already used stays in your utilization for up to 24 hours.

Scaling doesn't take the warehouse offline, and a temporary scale-up pays off the debt faster ([docs](https://learn.microsoft.com/en-us/fabric/enterprise/scale-capacity)).

### 9. Keep capacity overage as insurance

With **capacity overage** enabled, Fabric bills the excess usage instead of throttling ([docs](https://learn.microsoft.com/en-us/fabric/enterprise/capacity-overage-overview)). It costs **three times the pay-as-you-go rate**, and the threshold you set is **not a hard cap**.

It's worth enabling as insurance when an unavailable nightly load would cost more than the overage. But try hard never to use it. If it kicks in, the problem was noticed too late.

## Takeaway

SQL pools decide who gets the compute, but they don't make an expensive query cheap. For that, you need to find the query, fix it, or move it somewhere it can't hurt anyone. The capacity settings are there for the day all of that fails. If you're starting from scratch, start with three things: **check which application names really land in which pool**, **save the monitoring queries**, and **set a capacity alert at 80–90%**.

*More from the Fabric Warehouse in Practice series is coming soon.*
