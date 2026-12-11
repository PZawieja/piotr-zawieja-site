---
title: Your incremental model still reads the whole table
date: 2026-12-05
published_at: '2026-12-05T09:06:08Z'
slug: dbt-incremental-merge-reads-whole-table
description: 'A dbt merge reads the entire target table unless you tell it otherwise.
  incremental_predicates fix it: 100M rows read became 1.08M in my test.'
tags:
- dbt
- Snowflake
read_time: 6
status: published
feature_image: ../assets/posts/dbt-incremental-merge-reads-whole-table/cover.jpg
feature_image_alt: Miniature diorama of an e-bike depot on a concrete slab in a hazy
  brick warehouse. Long rows of grey e-bikes stand in racks; one rack of gold-tinted
  bikes sits under a gold pendant lamp, where a mechanic crouches checking a bike
  with a tablet, while a colleague with a clipboard stands at the end of the grey
  rows.
feature_image_caption: Check the rack where this week's returns are, not the whole
  depot.
---

I gave a 100-million-row dbt incremental model one day of new e-bike rides, 139,000 rows. To merge them, the warehouse read all 100,000,000 rows of the target table.

"Incremental" describes what lands in the table. What the warehouse reads to put it there is a separate bill, and by default it covers the whole table, every run.

<div class="post-brief">
<ul>
<li>Your <code>is_incremental()</code> filter shrinks the new rows, not the table searched.</li>
<li>That cost grows with history, so old models get quietly pricier.</li>
<li>The one-line fix creates silent duplicates when its window is too short.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">series</span>
<p><strong>The incremental bill, part 1 of 4.</strong> Next: layout, strategy choice, microbatch. Nordwind Rides is a fictional Hamburg e-bike rental; every number comes from a dbt-duckdb build I ran.</p>
</div>

---

## What a merge has to do

Picture a librarian shelving returned books. For each one she checks whether a copy is already on the shelf. Nobody told her that every return comes from the new-arrivals corner, so she walks every aisle in the building.

That is your merge. Here is Nordwind's model, the standard pattern:

```sql
{{ config(
    materialized='incremental',
    incremental_strategy='merge',
    unique_key='event_id'
) }}

SELECT
    event_id
    , ride_date
    , rider_id
    , amount_eur
    , loaded_at
FROM {{ source('raw', 'rides') }}
{% if is_incremental() %}
WHERE loaded_at > (SELECT MAX(loaded_at) FROM {{ this }})
{% endif %}
```

The `WHERE` clause filters the **source**. Merge is the default strategy on Snowflake, and dbt compiles the run into this:

```sql
MERGE INTO analytics.fct_rides AS DBT_INTERNAL_DEST
USING analytics.fct_rides__dbt_tmp AS DBT_INTERNAL_SOURCE
    ON (DBT_INTERNAL_SOURCE.event_id = DBT_INTERNAL_DEST.event_id)
WHEN MATCHED THEN UPDATE SET ...
WHEN NOT MATCHED THEN INSERT ...
```

Nothing in that `ON` clause limits `DBT_INTERNAL_DEST`, so every new key is looked up across the whole target. dbt's docs say it plainly: merge "can be expensive for large tables because it scans the entire destination table to determine what to update or insert."

<figure>
<picture>
<source media="(max-width: 600px)" srcset="../assets/posts/dbt-incremental-merge-reads-whole-table/merge-reads-mobile.svg">
<img src="../assets/posts/dbt-incremental-merge-reads-whole-table/merge-reads.svg" alt="Target table as 24 monthly blocks: no predicate reads all 24, a seven-day predicate reads one, a shuffled table reads all 24.">
</picture>
<figcaption>Same batch, three very different reads. The predicate helps only when the table's physical order lets the warehouse skip blocks.</figcaption>
</figure>

---

## A filter for the side you forgot

Nordwind's new rows are today's rides plus corrections from the last three days, so nothing older than a week can match. Tell the merge that with `incremental_predicates`:

```yaml
models:
  - name: fct_rides
    config:
      incremental_predicates:
        - "DBT_INTERNAL_DEST.ride_date >= DATEADD(day, -7, CURRENT_DATE)"
```

dbt pastes it into the `ON` clause unchecked. Why does one comparison save so much? Snowflake stores a table in micro-partitions and keeps the min and max of every column for each one. With `ride_date >= <a date>` in the query, it skips every micro-partition whose newest ride is older than the cutoff, without opening it. That skipping is called pruning.

<div class="pull-quote">
The <code>is_incremental()</code> filter shrinks what you bring. <code>incremental_predicates</code> shrinks where the warehouse looks.
</div>

---

## The measurements

Snowflake publishes no numbers for your merge, so I measured the mechanism locally. DuckDB also keeps min/max statistics per block of rows, and dbt-duckdb compiles the same `MERGE`. I generated two years of rides in date order, built the table with dbt, loaded one new day plus 2,000 corrections, and counted target rows read with DuckDB's profiler:

| Target | No predicate | 7-day predicate | Share read |
|---|---|---|---|
| 1M rows | 1,000,000 | 16,960 | 1.7% |
| 10M rows | 10,000,000 | 169,600 | 1.7% |
| 100M rows | 100,000,000 | 1,081,600 | 1.1% |

<img src="../assets/posts/dbt-incremental-merge-reads-whole-table/rows-scanned.png" alt="DuckDB profiler: the target scan reads 100,000,000 rows without a predicate and 1,081,600 with one.">

On a laptop, 0.61 seconds becoming 0.075 is nothing. On a warehouse billed by the second, a full scan that grows daily is the part of the bill you can remove. To check your own models, open the merge's Query Profile in Snowflake and compare **Partitions scanned** with **Partitions total** on the target's TableScan.

---

## Two ways the predicate goes wrong

### Too narrow: silent duplicates

The predicate changes what counts as a match. A row outside the window can't match, so the merge treats its key as new and **inserts it again**.

I reran the 1M test with corrections up to 14 days old against the 7-day predicate. dbt reported success. The table ended with 1,002,357 rows and 1,001,369 distinct keys. Snowflake's nondeterministic-merge error wouldn't fire either: it only catches one target row matching several source rows.

<img src="../assets/posts/dbt-incremental-merge-reads-whole-table/duplicates.png" alt="After a successful dbt run: 1,002,357 rows, 1,001,369 distinct event_ids, two rides listed twice.">

A 15-day window removed the duplicates and still read only 14% of the table. Measure how late your data really arrives before picking the number:

```sql
SELECT
    MAX(DATEDIFF('day', ride_date, loaded_at)) AS max_days_late
FROM raw.rides
WHERE loaded_at >= DATEADD('day', -90, CURRENT_DATE)
```

Set the window above the maximum with headroom, and keep a `unique` test on the key so a breach fails loudly. Data that arrives later than any sane window needs the patterns in the [late-arriving data post](late-arriving-data-dbt-incremental.html).

<div class="callout callout-warn">
<span class="callout-label">watch out</span>
<p>Compare the raw column with a constant of the same type. In DuckDB, <code>CURRENT_DATE - INTERVAL 7 DAY</code> is a timestamp, so every <code>ride_date</code> got cast and the merge read all 1,000,000 rows again. Snowflake warns that "not all predicate expressions can be used to prune", with a subquery as its example, so keep <code>SELECT MAX(...) FROM {{ this }}</code> out of the predicate too.</p>
</div>

### On a shuffled table, it saves nothing

I built the same 100M table with rows in random order and reran the merge. With or without the predicate, it read all 100,000,000 rows.

If every shelf holds books from every year, every shelf label says "2024 to 2026", and the librarian checks them all. Tables built by daily appends are usually in date order by accident. Tables full-refreshed from an unordered source often aren't. [Part 2](dbt-incremental-predicate-needs-sorted-table.html) is about fixing that.

<div class="decision-tree">
<p class="decision-tree-title">Should this model get incremental_predicates?</p>
<div class="decision-step">
  <span class="decision-q">Table under a few million rows</span>
  <span class="decision-a">Skip it. The scan is cheap; the duplicate risk isn't.</span>
</div>
<div class="decision-step">
  <span class="decision-q">Large table, new rows touch a known recent window</span>
  <span class="decision-a">Add it on the date column, wider than measured lateness.</span>
</div>
<div class="decision-step">
  <span class="decision-q">Partitions scanned barely moved after adding it</span>
  <span class="decision-a">The table isn't ordered by that column. See <a href="dbt-incremental-predicate-needs-sorted-table.html">part 2</a>.</span>
</div>
</div>

---

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>A merge searches the whole target by default</strong> — <code>is_incremental()</code> only limits the source, so cost grows with history.</li>
<li><strong>incremental_predicates limit the target side</strong> — rows read fell from 100,000,000 to 1,081,600 on a date-ordered table.</li>
<li><strong>A window shorter than your lateness duplicates rows</strong> — 988 rides were stored twice while dbt reported success.</li>
<li><strong>Write it so pruning can use it</strong> — raw column, same-type constant, no subquery, then confirm in the Query Profile.</li>
</ul>
</div>

## Sources and version notes

Checked on 3 December 2026. Demo: dbt-core 1.11.11, dbt-duckdb 1.10.1, DuckDB 1.5.3; synthetic rides over 730 days with an MD5 `event_id` unrelated to date order.

- dbt docs, [incremental strategy](https://docs.getdbt.com/docs/build/incremental-strategy) and [Snowflake configurations](https://docs.getdbt.com/reference/resource-configs/snowflake-configs): merge cost, `incremental_predicates`, merge as the Snowflake default.
- dbt-adapters, [default merge macro](https://github.com/dbt-labs/dbt-adapters/blob/main/dbt-adapters/src/dbt/include/global_project/macros/materializations/models/incremental/merge.sql): where predicates land in `ON`.
- Snowflake docs, [micro-partitions](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions): min/max metadata and pruning.
- DuckDB docs, [indexing](https://duckdb.org/docs/stable/guides/performance/indexing): zonemaps and row-group skipping.

Which of your incremental models would you check first, and do you know how late its data arrives?