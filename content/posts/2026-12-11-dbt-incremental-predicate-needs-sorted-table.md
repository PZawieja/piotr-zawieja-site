---
title: One SELECT DISTINCT switched off my incremental predicate
date: 2026-12-10
published_at: '2026-12-11T19:52:42Z'
slug: dbt-incremental-predicate-needs-sorted-table
description: 'A predicate only skips data the table keeps in order. A DISTINCT rebuild
  scrambled mine: 1.08M rows read became 100M. How to spot it and fix it.'
tags:
- dbt
- Snowflake
read_time: 6
status: published
feature_image: ../assets/posts/dbt-incremental-predicate-needs-sorted-table/cover.jpg
feature_image_alt: Miniature diorama of an archive on a concrete slab in a hazy warehouse.
  On the left, shelves of archive boxes stand in neat order and one worker on a step
  stool lifts down the single gold-lit box at the end. On the right, the shelves are
  half empty and boxes and loose papers cover the floor while a second worker with
  a trolley opens them one by one.
feature_image_caption: A date filter only skips what the shelf keeps in order.
---

Adding `DISTINCT` to a dbt model feels like the safest edit you can make. On my 100-million-row test table, it made the merge go from reading 1.08 million rows to reading all 100 million. The incremental predicate hadn't changed, and every run still passed.

A filter on a date column saves nothing by itself. It only works when the table is physically stored in date order. That order is a side effect of how the table was built, and you can lose it without noticing.

<div class="post-brief">
<ul>
<li>Pruning needs the table's physical order to match your filter.</li>
<li>That order comes from the build SQL, and one edit can scramble it.</li>
<li>Runs keep passing, so a scrambled table goes unnoticed while the bill grows.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">series</span>
<p><strong>The incremental bill, part 2 of 4.</strong> <a href="dbt-incremental-merge-reads-whole-table.html">Part 1</a> added <code>incremental_predicates</code> to a merge. Next: picking a strategy. Nordwind Rides is the same fictional Hamburg e-bike rental, and the numbers come from dbt-duckdb builds I ran.</p>
</div>

---

## Why a filter needs sorted data

Go back to part 1's librarian. Each shelf has a label: "rides from 3 to 11 March". To find this week's returns she reads the labels and walks only to shelves whose range reaches this week. The labels tell her which shelves to skip.

Warehouses do exactly that. Snowflake stores a table in micro-partitions and records the min and max of every column for each one. DuckDB keeps the same statistics per row group, and Databricks keeps them per file. A filter like `ride_date >= CURRENT_DATE - 7` skips every block whose max date falls before the cutoff. That skipping is called pruning.

The catch is in the label. A shelf holding rides from every month of two years is labelled "two years ago to today", so she has to walk to it. Same filter, very different walk.

<figure>
<picture>
<source media="(max-width: 600px)" srcset="../assets/posts/dbt-incremental-predicate-needs-sorted-table/block-ranges-mobile.svg">
<img src="../assets/posts/dbt-incremental-predicate-needs-sorted-table/block-ranges.svg" alt="Twelve blocks drawn as date-range bars. Date-ordered, the bars form a staircase and one reaches the seven-day cutoff. After DISTINCT, all twelve span two years and cross it.">
</picture>
<figcaption>Pruning reads only each block's min and max. Sorted blocks have short ranges, so the warehouse can skip most of them. In scrambled blocks every range covers almost two years, so nothing can be skipped.</figcaption>
</figure>

---

## The edit that scrambled the order

Nordwind's raw feed sometimes sends the same ride twice when the app retries an upload. Someone fixed the duplicates the quick way:

```sql
WITH rides AS (
    SELECT DISTINCT
        event_id
        , ride_date
        , rider_id
        , amount_eur
        , loaded_at
    FROM {{ source('raw', 'rides') }}
    {% if is_incremental() %}
    WHERE loaded_at > (SELECT MAX(loaded_at) FROM {{ this }})
    {% endif %}
)

SELECT * FROM rides
```

I built the 100M-row table both ways from the same date-ordered source, then ran part 1's merge: one new day plus 2,000 corrections, with the 7-day predicate. For each build I read DuckDB's per-row-group statistics and counted target rows read with its profiler:

| Build | Row groups reaching last 7 days | Avg date span per row group | Rows read by the merge |
|---|---|---|---|
| Plain `SELECT` | 9 of 814 | 0.9 days | 1,081,600 |
| `SELECT DISTINCT` | 816 of 816 | 727 days | 100,000,000 |
| `DISTINCT` + `ORDER BY ride_date` | 9 of 814 | 0.9 days | 1,081,600 |

Nothing failed. The model built, the merge succeeded, the row counts matched. Only the rows read changed.

Why does `DISTINCT` do this? It's a hash aggregation: each row is assigned to a bucket by a hash of its values, and the output comes out bucket by bucket. A hash of an MD5 key has nothing to do with dates, so every output block gets rides from the whole two years. A `GROUP BY event_id` dedupe did the same in my tests. A `QUALIFY ROW_NUMBER()` dedupe and the joins I tried kept the order, but only because DuckDB tries to preserve insertion order. Snowflake promises no row order without an `ORDER BY`, so don't count on any of them.

<div class="pull-quote">
The predicate decides what the warehouse may skip. The table's physical order decides what it can actually skip.
</div>

---

## Put the order back

The fix is to sort when the table is written. In dbt-duckdb, or any adapter without a clustering config, sort on the full build:

```sql
SELECT * FROM rides
{% if not is_incremental() %}
ORDER BY ride_date
{% endif %}
```

Incremental runs don't need it. Each batch is a few recent days, so the new blocks have narrow ranges anyway. On my laptop the sorted 100M rebuild took 64 seconds against 29 unsorted. You pay that once per full refresh, against a full scan on every run.

On Snowflake, use the config instead:

```sql
{{ config(
    materialized='incremental',
    unique_key='event_id',
    cluster_by=['ride_date'],
    incremental_predicates=[
        "DBT_INTERNAL_DEST.ride_date >= DATEADD(day, -7, CURRENT_DATE)"
    ]
) }}
```

I read the dbt-snowflake source for this. When dbt creates the table, `cluster_by` wraps your SQL in `SELECT * FROM (...) ORDER BY (ride_date)` and then runs `ALTER TABLE ... CLUSTER BY (ride_date)`. That sets a clustering key, so Snowflake's Automatic Clustering keeps the order as merges arrive, and it consumes credits to do so. Because dbt applies it at creation, an existing model picks it up on its next `--full-refresh`. The [clustering keys post](snowflake-clustering-keys-guide.html) covers when that ongoing cost pays off. If corrections only touch the last few days, a sorted full refresh may be all you need.

To check a table, ask Snowflake how well its blocks follow the column:

```sql
SELECT SYSTEM$CLUSTERING_INFORMATION('analytics.fct_rides', '(ride_date)');
```

An `average_depth` near 1 means each date sits in very few micro-partitions. A high value is the shelf-of-everything problem. Then confirm in the merge's Query Profile that **Partitions scanned** dropped well below **Partitions total**.

### Other warehouses

| Engine | What lets it skip data | dbt config |
|---|---|---|
| Snowflake | Min/max per micro-partition, which follows the order rows were written in | `cluster_by` |
| BigQuery | Partitions, which are physically separate whatever the build SQL does | `partition_by`, `require_partition_filter` |
| Databricks | Min/max per file | `liquid_clustered_by` or `auto_liquid_cluster` |

BigQuery partitions are the exception: a `DISTINCT` can't mix rows from different partitions. It still prunes only when the filter on the partition column is a constant. Its docs show that a subquery on table values doesn't limit the partitions scanned.

---

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>A predicate only skips data the table keeps in order</strong> — pruning reads each block's min and max, never the filter's intent.</li>
<li><strong>Order is a side effect of the build SQL</strong> — a <code>DISTINCT</code> rebuild took the merge from 1,081,600 rows read to all 100,000,000.</li>
<li><strong>Sort on the full build</strong> — <code>ORDER BY</code> when not incremental, or <code>cluster_by</code> on Snowflake, which also sets a clustering key that costs credits.</li>
<li><strong>Check it, because no run will fail</strong> — <code>SYSTEM$CLUSTERING_INFORMATION</code> and Partitions scanned show what success messages never will.</li>
</ul>
</div>

## Sources and version notes

Checked on 3 December 2026. Demo: dbt-core 1.11.11, dbt-duckdb 1.10.1, DuckDB 1.5.3; the same synthetic two-year ride table as part 1, built from a date-ordered source.

- dbt-adapters, [dbt-snowflake create table macro](https://github.com/dbt-labs/dbt-adapters/blob/main/dbt-snowflake/src/dbt/include/snowflake/macros/relations/table/create.sql): `ORDER BY` and `ALTER TABLE ... CLUSTER BY` from `cluster_by`.
- Snowflake docs, [clustering keys](https://docs.snowflake.com/en/user-guide/tables-clustering-keys) and [SYSTEM$CLUSTERING_INFORMATION](https://docs.snowflake.com/en/sql-reference/functions/system_clustering_information): automatic maintenance, credit cost, DML reducing clustering, `average_depth`.
- dbt docs, [BigQuery configs](https://docs.getdbt.com/reference/resource-configs/bigquery-configs) and [Databricks configs](https://docs.getdbt.com/reference/resource-configs/databricks-configs): `partition_by`, `require_partition_filter`, `liquid_clustered_by`, `auto_liquid_cluster`.
- Google Cloud docs, [querying partitioned tables](https://cloud.google.com/bigquery/docs/querying-partitioned-tables): which filters prune.
- Databricks docs, [data skipping](https://docs.databricks.com/aws/en/delta/data-skipping): per-file min/max statistics.

Which of your large models was last rebuilt by a query with a `DISTINCT` or `GROUP BY` in it?