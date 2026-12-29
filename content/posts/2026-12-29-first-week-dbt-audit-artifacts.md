---
title: 'First-week dbt audit, Part 1: The list is already in target/'
date: 2026-12-29
slug: first-week-dbt-audit-artifacts
description: 'Before judging a new dbt project''s SQL, query the files every build
  leaves in target/: hardcoded rules, a view paid for four times, the critical path.'
tags:
- dbt
- data-quality
read_time: 7
status: published
feature_image: ../assets/posts/first-week-dbt-audit-artifacts/cover.png
feature_image_alt: Overhead photo of a mechanic's wooden workbench. A closed metal
  toolbox and a buckled canvas wrench roll sit untouched beside a handheld diagnostic
  scanner and its cable, while the mechanic's hands trace one gold-lit row on a long
  folded printout, pencil ready.
feature_image_caption: Read what the build already logged before you open the SQL.
published_at: '2026-12-29T22:09:11Z'
---

The first week in a new analytics engineering job tends to go the same way: open the biggest model, wince, start a list. It's a list of opinions. The project has already written a better one, with numbers in it. It sits in `target/`, where every `dbt build` leaves a `manifest.json` and a `run_results.json`.

<div class="post-brief">
<ul>
<li>Reading SQL shows what looks wrong, not what it costs.</li>
<li>Halving the work barely moved the finish time.</li>
<li>Five DuckDB queries, one afternoon, nothing installed in their repo.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">series</span>
<p>Part 1 of <em>The first-week dbt audit</em>: Part 1: The list is already in target/ (this post) · Part 2: Signals that never fire · Part 3: Silent failures and alerts that say nothing · Part 4: Contracts that keep the fixes fixed</p>
<p>Ría Bikes is fictional: a Bilbao bike-share with 30 million trips in a dbt-duckdb project, and I planted its problems. Every output is from my runs on dbt-core 1.11.11, dbt-duckdb 1.10.1 and DuckDB 1.5.3.</p>
</div>

---

## Two files, one afternoon

A mechanic reads the car's logs before opening the engine. dbt keeps two. `manifest.json` is the wiring diagram: every model's config, raw SQL and parents. `run_results.json` is the trip log: how long each node took in the last run. Copy `target/` from the last full production build (not a partial `-s` run), and DuckDB reads both without touching the warehouse:

```sql
CREATE OR REPLACE VIEW nodes AS
SELECT
    n.key AS unique_id
    , n.value ->> 'name' AS name
    , n.value ->> 'resource_type' AS resource_type
    , n.value -> 'config' ->> 'materialized' AS materialized
    , n.value ->> 'raw_code' AS raw_code
    , CAST(n.value -> 'depends_on' -> 'nodes' AS VARCHAR []) AS parents
FROM read_json_objects(
    'target/manifest.json', maximum_object_size = 1000000000
) AS m
    , json_each(m.json -> 'nodes') AS n;

CREATE OR REPLACE VIEW runs AS
SELECT
    r.unique_id
    , r.execution_time
    , list_filter(r.timing, lambda t: t.name = 'execute')[1].completed_at AS completed_at
FROM (
    SELECT UNNEST(results) AS r
    FROM read_json('target/run_results.json', maximum_object_size = 1000000000)
);
```

Run it once with `duckdb audit.duckdb < setup.sql`. The limit matters: a large manifest is one JSON object over DuckDB's 16 MB default. Ría Bikes' build had just passed with `PASS=14 WARN=0 ERROR=0`, so none of what follows would reach an alert.

<div class="callout callout-info">
<span class="callout-label">context</span>
<p><a href="dbt-layers-enforced-in-ci.html">dbt_project_evaluator</a> already checks the DAG's shape, such as long view chains and untested primary keys. None of its rules looks for a <code>1.21</code> in the SQL or at a model's runtime. Version 2 needs dbt 2.0.</p>
</div>

---

## Hardcoded values are business rules without a name

A literal in SQL is a sticky note on a monitor: fine until someone else sits at the desk. This lists dates, ID lists and decimal multipliers in every model, grouped by value:

```sql
SELECT
    literal
    , LIST(name ORDER BY name) AS models
FROM (
    SELECT
        name
        , UNNEST(regexp_extract_all(
            raw_code
            , '''\d{4}-\d{2}-\d{2}''|(?i:in)\s*\([\d,\s]+\)|[*/]\s*\d+\.\d+'
        )) AS literal
    FROM nodes
    WHERE resource_type = 'model'
)
GROUP BY literal
ORDER BY LEN(models) DESC, literal;
```

```text
$ duckdb audit.duckdb < hardcoded.sql
┌──────────────┬──────────────────────────────────────────────┐
│   literal    │                    models                    │
│   varchar    │                  varchar[]                   │
├──────────────┼──────────────────────────────────────────────┤
│ IN (17, 42)  │ [fct_daily_revenue, rpt_station_utilisation] │
│ '2024-01-01' │ [fct_daily_revenue]                          │
│ '2026-12-01' │ [rpt_rider_minutes]                          │
│ / 1.21       │ [fct_daily_revenue]                          │
└──────────────┴──────────────────────────────────────────────┘
```

`IN (17, 42)` drops the test stations in two models, while the raw stations table already marks them `kind = 'test'`. The third will likely come from someone who never saw the list. `'2026-12-01'` meant "this month" when written; from January the report quietly covers two. `/ 1.21` is Spain's general VAT rate, right until a rate or a country changes.

Name each rule once: an `is_test_station` column in staging, a var for the VAT rate, a relative date. The pattern is a starter: it misses literals inside macros, strings like `plan = 'enterprise'` and `1.21 * x`.

---

## A view is paid for by every model that reads it

A view is a recipe, not a dish: its query runs again inside every child that reads it. So is an ephemeral model's. This adds up their children:

```sql
SELECT
    v.name AS view_model
    , COUNT(*) AS child_models
    , ROUND(SUM(r.execution_time), 1) AS child_seconds
FROM nodes AS v
INNER JOIN nodes AS c ON LIST_CONTAINS(c.parents, v.unique_id)
INNER JOIN runs AS r ON c.unique_id = r.unique_id
WHERE v.materialized IN ('view', 'ephemeral') AND c.resource_type = 'model'
GROUP BY v.name
ORDER BY child_seconds DESC;
```

<img src="../assets/posts/first-week-dbt-audit-artifacts/view-paid-four-times.png" alt="Build log: four marts reading int_trips_enriched took 4.3 to 8.9 s; the query sums them to 22.4 child seconds.">

`int_trips_enriched` joins 30 million trips to stations and payments, and four marts read it, so the join ran four times. The 22.4 seconds include the children's own work, so they cap the saving rather than predict it. One line at the top of the model makes it a table:

```sql
{{ config(materialized="table") }}
```

Two numbers for before and after: work summed over all nodes, and time on the clock.

```sql
SELECT
    (SELECT ROUND(SUM(execution_time), 1) FROM runs) AS work_seconds
    , ROUND(elapsed_time, 1) AS wall_seconds
FROM read_json('target/run_results.json', maximum_object_size = 1000000000);
```

Before: 24.1 seconds of work, 10.3 on the clock. After: 11.2 of work, 10.0 on the clock. About half the work was gone and the clock barely moved: 10.2 to 10.8 seconds over three builds before, 10.0 to 10.6 after.

<figure>
<picture>
<source media="(max-width: 600px)" srcset="../assets/posts/first-week-dbt-audit-artifacts/where-the-seconds-go-mobile.svg">
<img src="../assets/posts/first-week-dbt-audit-artifacts/where-the-seconds-go.svg" alt="Part of Ría Bikes' DAG: four models each run the join of the view int_trips_enriched; the critical path is int_trips_enriched, fct_trips, rpt_monthly_rides.">
</picture>
<figcaption>Work counts every node's seconds, tests included; waiting follows the gold chain. Simplified.</figcaption>
</figure>

---

## The build waits on its longest chain

dbt runs models in parallel, and the build ends when the longest dependency chain does: the critical path. This walks it back from the last node to finish, each step to the parent that finished last:

```sql
WITH RECURSIVE path AS (
    SELECT
        arg_max(unique_id, completed_at) AS unique_id
        , 1 AS step
    FROM runs
    UNION ALL
    SELECT
        arg_max(r.unique_id, r.completed_at)
        , p.step + 1
    FROM path AS p
    INNER JOIN nodes AS n ON p.unique_id = n.unique_id
    INNER JOIN runs AS r ON LIST_CONTAINS(n.parents, r.unique_id)
    GROUP BY p.step
)
SELECT
    n.name
    , n.materialized
    , ROUND(r.execution_time, 1) AS seconds
FROM path AS p
INNER JOIN nodes AS n ON p.unique_id = n.unique_id
INNER JOIN runs AS r ON p.unique_id = r.unique_id
ORDER BY p.step DESC;
```

<img src="../assets/posts/first-week-dbt-audit-artifacts/critical-path-moves.png" alt="Critical path in three runs: fct_trips at 8.9 s; int_trips_enriched then fct_trips; fct_trips at 0.2 s. Wall time 10.3, 10.0, 6.9 s.">

Before any fix, the path ran through `fct_trips`: 8.9 seconds rebuilding all 30 million trips for the one report that reads it. With the view as a table, the join became its own 4.9-second step and `fct_trips` copied it afterwards (3.5): a barely shorter chain. The copy is the target, and trips are append-only:

```sql
{{ config(materialized="incremental", unique_key="trip_id") }}

SELECT * FROM {{ ref('int_trips_enriched') }}
{% if is_incremental() %}
WHERE started_at > (SELECT MAX(started_at) FROM {{ this }})
{% endif %}
```

With one more day loaded (32,000 trips), `fct_trips` took 0.2 seconds and the build 6.9 on the clock. Next on the path is `int_trips_enriched`, a 5.0-second full rebuild. One caution: `started_at > MAX(started_at)` drops trips that arrive late (see <a href="late-arriving-data-dbt-incremental.html">late-arriving data</a>).

The walk is an estimate. It skips tests, which in `dbt build` hold back their model's children (`unique_fct_trips_trip_id` added 0.3 to 0.4 seconds in every run), and ephemeral models, which never reach `run_results.json`. Sum the path's seconds: near the clock (9.9 against 10.3) means the build waits on the chain; far below, on free threads.

<div class="decision-tree">
<p class="decision-tree-title">What the artifacts tell you in week one</p>
<div class="decision-step">
  <span class="decision-q">A business rule written as a literal</span>
  <span class="decision-a">Name it once: <strong>a column, a var or a seed</strong></span>
</div>
<div class="decision-step">
  <span class="decision-q">A view or ephemeral model with several slow children</span>
  <span class="decision-a">Make it a <strong>table</strong>, compare work seconds</span>
</div>
<div class="decision-step">
  <span class="decision-q">A full rebuild on the critical path</span>
  <span class="decision-a"><strong>Incremental</strong>, or drop the copy</span>
</div>
</div>

Part 2 goes after what's still planted in Ría Bikes: a payments source with no freshness check and eight-day-old rows.

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>A literal is a rule with no owner</strong>: name it before a second model copies it.</li>
<li><strong>Work and waiting are different numbers</strong>: wall time falls only when the critical path gets shorter.</li>
<li><strong>The critical path moves</strong>: re-run the query after every fix.</li>
</ul>
</div>

## Sources and version notes

Checked on 29 December 2026. Versions as in the series box, 4 dbt threads, fictional data; laptop timings vary by up to a second between runs.

- dbt docs: [manifest.json](https://docs.getdbt.com/reference/artifacts/manifest-json) (schema v12 for dbt 1.8 to 2.0), [run_results.json](https://docs.getdbt.com/reference/artifacts/run-results-json), [build](https://docs.getdbt.com/reference/commands/build).
- [dbt_project_evaluator rules](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/).
- DuckDB 1.5 docs: [loading JSON](https://duckdb.org/docs/1.5/data/json/loading_json), [JSON functions](https://duckdb.org/docs/1.5/data/json/json_functions), [aggregates](https://duckdb.org/docs/1.5/sql/functions/aggregates), [lambdas](https://duckdb.org/docs/1.5/sql/functions/lambda) (`lambda t:` replaces `t ->`, deprecated since 1.3).

What was the first thing you fixed in the last dbt project you inherited, and would its artifacts have pointed you there?