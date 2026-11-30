---
title: 'Building a Churn Early-Warning Platform, Part 2: The Account × Week Spine'
date: 2026-11-30
slug: churn-ewp-02-spine
description: Aggregating usage events directly loses zero-activity weeks — and silence
  is the strongest churn signal. Here is the spine pattern that makes it visible.
tags:
- dbt
read_time: 9
feature_image: ../assets/posts/churn-ewp-02-spine/cover.jpg
feature_image_alt: "Isometric illustration of a warehouse wall of pigeonhole shelves laid out as a grid, most slots holding small parcels. One run of slots in a single row is empty and lined in gold. A person on a rolling ladder shines a flashlight into the empty slots while a second person with a clipboard looks up from below."
feature_image_caption: "Every account gets a slot for every week, so the empty ones show up."
status: published
published_at: '2026-11-30T16:07:34Z'
---

The strongest churn signal in your data is a row that doesn't exist.

Most time-series work starts by aggregating events: group product events by account and week, sum them up, done. It works right up until an account goes dark. Zero activity means zero events. Zero events means no rows. No rows means the account drops out of your aggregation, and the one fact you needed most, that it stopped engaging, goes with it.

<div class="post-brief">
<ul>
<li>Event-based weekly reports silently drop accounts that went quiet.</li>
<li>Those quiet weeks are often the earliest churn warning you get.</li>
<li>One dbt model makes them visible; one incremental trap can undo it.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">series</span>
<p>Part 2 of <em>Building a Churn Early-Warning Platform</em>: Part 1: Architecture before SQL · Part 2: The account × week spine (this post) · Part 3: Feature engineering · Part 4: Scoring, alerts & history · Part 5: One file, no server · Part 6: When the ML model disagrees</p>
<p>Code: <a href="https://github.com/PZawieja/churn-early-warning-platform">github.com/PZawieja/churn-early-warning-platform</a></p>
</div>

In B2B SaaS, an account that generated 400 events a week for three months and now generates none is in serious trouble. Start from events and you will never see those empty weeks, because they don't exist in the event log. The spine pattern fixes that.

---

## The problem, made concrete

Two approaches, same source data. The only difference is whether you generate a spine first.

**Without a spine — events-only aggregation.** The week of Jun 8 simply doesn't appear. If acc_001 had no activity that week, there's no row. The gap is invisible.

| account_id | week_start | event_count | wau |
|---|---|---|---|
| acc_001 | 2026-06-22 | 156 | 12 |
| acc_001 | 2026-06-15 | 118 | 9 |
| acc_001 | 2026-06-01 | 88 | 7 |
| *(2026-06-08 — zero activity, so zero rows)* | | | |

**With a spine — the silent week is an explicit zero.**

| account_id | week_start | event_count | wau |
|---|---|---|---|
| acc_001 | 2026-06-22 | 156 | 12 |
| acc_001 | 2026-06-15 | 118 | 9 |
| acc_001 | 2026-06-08 | **0** | **0** |
| acc_001 | 2026-06-01 | 88 | 7 |

That zero row is the signal. The account went dark for a week. With events-only aggregation you'd never know. With a spine it's a queryable fact, and downstream models can compute rolling averages across it, flag it as `is_zero_usage_week = true`, and weight it into the churn score.

---

## What a spine is

A spine is a complete set of rows that *should* exist, built before you touch any event data. For a weekly account report, the spine is every `account × week` combination across your analysis window.

You generate it first. Then you left-join events onto it.

That left join is the key move. Accounts with no events in a given week get a row with `NULL` event data, which you `COALESCE` to zero. The zero becomes a fact you can query instead of a gap you can't see.

```sql
with weeks as (
    select unnest(range(12)) as n
),

spine as (
    select
        a.account_id,
        (date_trunc('week', current_date) - (n * interval '1 week'))::date as week_start
    from stg_accounts a
    cross join weeks
    where a.is_active = true
),

activity as (
    select
        s.account_id,
        s.week_start,
        coalesce(e.wau, 0)             as wau,
        coalesce(e.event_count, 0)     as event_count,
        coalesce(e.distinct_users, 0)  as distinct_users
    from spine s
    left join product_events e
        on  e.account_id = s.account_id
        and e.week_start = s.week_start
)
```

Every account. Every week. No gaps. With 15 accounts and a 12-week window, the spine is exactly 180 rows before any event data is involved:

| account_id | week_start |
|---|---|
| acc_001 | 2026-04-06 |
| acc_001 | 2026-04-13 |
| … | … |
| acc_001 | 2026-06-22 |
| acc_002 | 2026-04-06 |
| acc_002 | 2026-04-13 |
| … | … |

180 rows guaranteed. Then the left join fills in event data where it exists and leaves NULL (coalesced to 0) where it doesn't.

<div class="callout callout-tip">
<span class="callout-label">tip</span>
<p>Start with 12 weeks of history. Too short and rolling averages get noisy, with a single odd week dominating the window. Too long and you're weighting behavior from before the account's current usage pattern stabilised. Adjust based on your sales cycle length; 12 weeks works well for a 90-day renewal window.</p>
</div>

---

## Why it matters for window functions

<div class="pull-quote">With a complete spine, row counting and time counting are equivalent. <code>ROWS BETWEEN 3 PRECEDING</code> is always exactly four weeks, because there are always exactly four rows.</div>

Rolling averages use `ROWS BETWEEN N PRECEDING AND CURRENT ROW`. This counts physical rows, not calendar intervals. If your data has gaps (missing weeks for inactive accounts), "3 preceding rows" can span 3 months instead of 3 weeks.

With a complete spine, that ambiguity disappears. There is always exactly one row per account per week. Row counting and time counting are equivalent.

```sql
avg(wau) over (
    partition by account_id
    order by week_start
    rows between 3 preceding and current row
) as wau_rolling_4w,

avg(wau) over (
    partition by account_id
    order by week_start
    rows between 7 preceding and 4 preceding
) as wau_rolling_prev_4w
```

`wau_rolling_4w` is the current 4-week average. `wau_rolling_prev_4w` is the prior 4-week average. The ratio between them is `usage_trend_pct`, the most predictive signal in the whole churn model. Three accounts with very different trajectories:

| account_id | week_start | wau | wau_rolling_4w | wau_rolling_prev_4w | usage_trend_pct |
|---|---|---|---|---|---|
| acc_011 | 2026-06-22 | 0 | 2.5 | 18.0 | **−86%** |
| acc_002 | 2026-06-22 | 3 | 4.5 | 9.2 | **−51%** |
| acc_001 | 2026-06-22 | 12 | 11.8 | 10.5 | **+12%** |

acc_011 dropped from an 18-WAU average to near-zero. Without the spine, those zero weeks are invisible and the trend calculation can't be computed at all. You'd have fewer rows than the window requires, and the window function would give you an average over whatever rows exist, which could span months.

<div class="callout callout-warn">
<span class="callout-label">watch out</span>
<p>The unique key on <code>(account_id, week_start)</code> is the most important dbt test in the whole pipeline. If it fails because events were loaded twice or the spine generator produced duplicates, your window functions are computing over duplicate rows and every rolling average is wrong. Add <code>dbt_utils.unique_combination_of_columns</code> to this model before anything else downstream depends on it.</p>
</div>

---

## The DuckDB implementation

Snowflake has a native row generator: `table(generator(rowcount => 12))` with `seq4()` for sequential integers. DuckDB doesn't. The equivalent is:

```sql
select unnest(range(12)) as n
```

`range(12)` generates the array `[0, 1, 2, ..., 11]`. `unnest()` expands it into rows. Each value of `n` is then used to step back `n` weeks from the current Monday:

```sql
(date_trunc('week', current_date) - (n * interval '1 week'))::date
```

`date_trunc('week', current_date)` returns the Monday of the current week. Subtracting `n` weeks gives you the Monday `n` weeks ago. The `::date` cast strips the time component so joins against `week_start` in the event table work cleanly.

<div class="callout callout-warn">
<span class="callout-label">watch out</span>
<p><code>date_trunc('week', ...)</code> returns Monday in DuckDB (ISO week standard). If your product events table uses Sunday-start weeks, adjust with <code>- interval '1 day'</code> before truncating, or your spine weeks won't align with event weeks and the left join will produce all NULLs.</p>
</div>

The full cross join gives you `15 accounts × 12 weeks = 180 rows`, the complete analysis spine before any event data is involved. I build it from `stg_accounts` directly, never from event data, because the account dimension is the authority on which accounts exist.

---

## The incremental trap

The spine model is materialized as an incremental table. On subsequent runs it only processes new data. But `cross join weeks` generates rows for the *current* 12-week window every time — including weeks that already exist in the table.

Without an incremental filter on the source events, every run reprocesses all 12 weeks of event data. At small scale this is fine. At 25 million events per week on Snowflake it's expensive.

The fix is the `is_incremental()` guard on the event source:

```sql
{% if is_incremental() %}
    where event_ts >= date_trunc('week', current_date) - interval '13 weeks'
{% endif %}
```

On incremental runs, only the last 13 weeks of events are read. The 13-week filter (not 12) gives you a one-week buffer for the current partial week: events that landed since the last run but belong to the current week still get included. On full refreshes (`dbt run --full-refresh`), the filter is absent and all events are processed.

The unique key `(account_id, week_start)` handles deduplication: new weeks insert, existing weeks merge. If a week's data changes between runs (late-arriving events, corrected records), the merge updates it.

---

## What this row enables

This is a single row from `int_account_activity_weekly` for acc_002, an account heading toward churn. Every churn signal downstream is derived from rows shaped exactly like this:

| column | value | what it means |
|---|---|---|
| account_id | acc_002 | |
| week_start | 2026-06-22 | |
| wau | 3 | 3 active users this week |
| wau_rolling_4w | 4.5 | avg WAU last 4 weeks |
| wau_rolling_prev_4w | 9.2 | avg WAU the 4 weeks before that |
| usage_trend_pct | −0.51 | **51% drop** in engagement |
| active_user_ratio | 0.15 | 3 of 20 contracted seats active |
| days_to_renewal | 16 | renewal in 16 days |
| days_since_last_event | 2 | someone did log in recently |

At a glance: declining engagement, low seat utilization, renewal in two weeks. The scoring model will flag this account HIGH. The alert will reach a CSM. That sequence starts here, with a row that exists only because the spine generated it. There may be weeks in acc_002's history where there were no events at all, and those silent weeks are part of the rolling average that computed `usage_trend_pct = −0.51`.

*The full model is in [`models/intermediate/int_account_activity_weekly.sql`](https://github.com/PZawieja/churn-early-warning-platform/blob/main/models/intermediate/int_account_activity_weekly.sql) in the repo.*

The spine gives us the shape. Part 3 is about what to measure inside it: which signals actually predict churn, why `active_user_ratio` beats raw WAU, and one placement decision I'd make differently today.

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>Generate the spine first, then left-join events.</strong> Never aggregate from events directly — zero-activity weeks are invisible from the event table, and silence is a signal.</li>
<li><strong>COALESCE every nullable column after the join.</strong> NULL and zero are not the same downstream. A NULL WAU means "no data" to some functions; a zero means "no activity." Make it explicit.</li>
<li><strong>A complete spine makes ROWS BETWEEN N PRECEDING reliable.</strong> Without it, the window covers whatever rows exist, which may span months. With it, row counting and time counting are equivalent.</li>
<li><strong>The is_incremental() guard is not optional at scale.</strong> Without it, every dbt run reprocesses the full history. The 13-week filter (not 12) gives a one-week buffer for late-arriving events.</li>
<li><strong>unique_combination_of_columns(account_id, week_start) is the grain test.</strong> unique on account_id alone always passes on a spine — it tells you nothing. Only the combination test validates the actual grain.</li>
</ul>
</div>