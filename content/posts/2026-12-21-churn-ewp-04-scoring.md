---
title: 'Building a Churn Early-Warning Platform, Part 4: Scoring, Alerts, and the
  Memory a Weekly Score Lacks'
date: 2026-12-21
slug: churn-ewp-04-scoring
description: How to turn 8 signals into one auditable score, route the right alerts
  to CSMs, and track how long accounts have been at risk — not just where they are
  now.
tags:
- dbt
read_time: 11
status: published
published_at: '2026-12-21T09:05:52Z'
---

If a product manager can't argue with your churn score in a meeting, nobody will act on it.

That is the bar I set for version one. Every number traceable. Every weight arguable. "Why is this account HIGH?" gets a three-sentence answer, and nobody has to call a data engineer into the room to give it.

<div class="post-brief">
<ul>
<li>A churn score nobody can explain is a score nobody uses.</li>
<li>Weekly scores forget how long an account has been in trouble.</li>
<li>Auditable sub-scores, one routing column and snapshots solve both.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">series</span>
<p>Part 4 of <em>Building a Churn Early-Warning Platform</em>: Part 1: Architecture before SQL · Part 2: The account × week spine · Part 3: Feature engineering · Part 4: Scoring, alerts & history (this post) · Part 5: One file, no server · Part 6: When the ML model disagrees</p>
<p>Code: <a href="https://github.com/PZawieja/churn-early-warning-platform">github.com/PZawieja/churn-early-warning-platform</a></p>
</div>

This post is how I built the scoring to clear that bar on day 1 and still swap in ML on day 90.

---

## The two-level aggregation pattern

The temptation when building a scoring model is to go straight from raw signals to a weighted final score. Eight inputs, one formula, done. The problem: when the formula is wrong (and it will be, at least partially), you can't tell which signal is responsible without recomputing everything.

Two levels of aggregation solve this:

1. **Sub-scores:** each raw signal scaled independently to 0–100
2. **Component averages:** sub-scores averaged within usage, commercial, and support
3. **Weighted final:** component averages combined at 45/30/25

```sql
-- sub-score: each signal scaled 0-100
greatest(0, least(100,
    case
        when usage_trend_pct < -0.50 then 100
        when usage_trend_pct < -0.25 then 75
        when usage_trend_pct < 0     then 40
        else 0
    end
)) as usage_trend_score,

-- component average
(usage_trend_score + active_user_ratio_score + feature_breadth_score + recency_score) / 4.0
    as usage_component,

-- weighted final
(usage_component * 0.45) + (commercial_component * 0.30) + (support_component * 0.25)
    as risk_score
```

The blast radius of any change is now bounded. Adjusting the WAU trend thresholds changes `usage_trend_score`, which changes `usage_component`, which changes `risk_score`, and leaves every commercial and support formula completely untouched. Adjusting the 45/30/25 weights changes only the final line. Each layer absorbs one type of change and passes through the rest.

You will learn things about your data that break your first formula. This structure is what lets you fix one piece at a time.

---

## The clamping pattern

`greatest(0, least(100, raw_score))` around every sub-score isn't defensive programming for its own sake. It's a contract.

Scoring formulas get iterated. The thresholds that seemed reasonable at design time get tuned after the first few weeks of live data. New signals get added. A formula that was safely bounded at implementation can drift outside 0–100 after a weight change without anyone noticing, until the component average is 140 and the final score is 93 when it should be 72.

Clamping once at the sub-score level means components and final scores are always in range. No guards needed at the aggregation layers. The invariant holds regardless of what happens to individual signal formulas during iteration.

---

## top_risk_driver: routing without expertise

A CSM receiving an alert with `risk_score: 64` and eight signal values needs to make a decision: what kind of conversation is this? They shouldn't have to parse the numbers to figure that out.

`top_risk_driver` answers it:

```sql
case
    when usage_component >= greatest(commercial_component, support_component) then 'usage'
    when commercial_component >= support_component then 'commercial'
    else 'support'
end as top_risk_driver
```

<div class="pull-quote">Same MEDIUM tier, different playbook. top_risk_driver is the column that routes a CSM to the right conversation without requiring them to be a data analyst.</div>

acc_002 and acc_011 both score MEDIUM this week. acc_002's top driver is commercial: 16 days to renewal, 15% seat utilization. That's a contract conversation: what does the account need to sign? acc_011's top driver is usage: 86% WAU drop, one feature used. That's a re-engagement conversation: who's the internal champion, what changed, can we run a training session?

The CSM for acc_002 shows up with a renewal offer ready. The CSM for acc_011 shows up with a product adoption playbook. Without `top_risk_driver`, both show up having read the same eight numbers and drawn their own conclusions. Some of those conclusions will be right.

---

## alert_priority: four levels, not two

HIGH and LOW is too coarse for a real CSM queue. "Everything is HIGH" produces alert fatigue. "Only confirmed-critical accounts get through" misses the MEDIUM accounts that were about to renew.

Four tiers:

<div class="ts-block">
<div class="ts-row">
  <span class="ts-label">① CRITICAL</span>
  <span class="ts-desc">HIGH risk + ≤14 days to renewal. Call today. This account has crossed the health threshold and has almost no time left in the intervention window.</span>
</div>
<div class="ts-row">
  <span class="ts-label">② URGENT</span>
  <span class="ts-desc">HIGH risk + ≤30 days. This week. Still enough time for one meaningful touchpoint before the renewal decision solidifies.</span>
</div>
<div class="ts-row">
  <span class="ts-label">③ HIGH</span>
  <span class="ts-desc">All other HIGH accounts. In the queue, no immediate deadline — but these are accounts trending in the wrong direction and should be on the CSM's radar.</span>
</div>
<div class="ts-row">
  <span class="ts-label">④ WATCH</span>
  <span class="ts-desc">MEDIUM risk + ≤90 days to renewal. The highest-ROI segment for proactive outreach: not yet high-risk, but the renewal window is closing. Waiting for these to go HIGH loses the intervention advantage.</span>
</div>
</div>

The WATCH tier is the one most systems miss. An account at MEDIUM risk with 60 days to renewal is still actionable. A well-timed QBR, expanded onboarding, or usage review can change the trajectory. Waiting until it crosses HIGH at day 25 leaves almost no room.

The scoring output against the seed data:

| account_id | usage_score | commercial_score | support_score | risk_score | risk_tier |
|---|---|---|---|---|---|
| acc_002 | 60.0 | 78.0 | 20.0 | 64.0 | MEDIUM |
| acc_011 | 76.0 | 35.0 | 15.0 | 55.0 | MEDIUM |
| acc_009 | 25.0 | 80.0 | 10.0 | 46.3 | MEDIUM |
| acc_001 | 8.0 | 12.0 | 0.0 | 8.1 | LOW |

And the audit trail for acc_002, where every number traces back to a business rule:

| component | sub-scores | component score | weight | contribution |
|---|---|---|---|---|
| Usage | trend 75 + utilization 65 + breadth 40 + recency 0 | 45.0 | ×0.45 | 20.3 |
| Commercial | renewal 90 + seat util 90 + payment 0 + downgrade 0 | 45.0 | ×0.30 | 13.5 |
| Support | P1P2 35 + open 20 + resolution 0 | 18.3 | ×0.25 | 4.6 |
| | | | **risk_score** | **38.3** |

Any PM can point to any cell and ask "why is this 90?" The answer is always a business rule, not a black box. That's the property that earns trust before you earn the right to ask stakeholders to trust a model they can't see inside.

The alert queue this week against the seed data has one account:

| account_id | plan | mrr | days_to_renewal | risk_score | alert_priority | top_risk_driver |
|---|---|---|---|---|---|---|
| acc_002 | growth | $1,200 | 16 | 64 | 4 — WATCH | usage |

Renewal in 16 days, usage down 51%, 3 of 20 seats active. The model flagged exactly the right account.

---

## The problem with a stateless weekly score

The score tells you where an account is. It does not tell you how long it's been there.

An account that crossed into HIGH this week and an account that's been HIGH for six consecutive weeks look identical in a weekly scoring model. Both are "HIGH." But they are completely different CSM situations. Week 1 HIGH gets a discovery call: find out what changed, and whether it's a blip or a trend. Week 6 HIGH gets a save conversation. The trajectory is clear, the window is closing, and the only question left is what it takes to keep the account.

A weekly score can't distinguish them. A snapshot can.

<div class="pull-quote">A CSM seeing HIGH for the first time will open a discovery conversation. One calling an account that's been HIGH for 6 weeks will skip discovery and go straight to the save offer. The snapshot is what tells them which script to run.</div>

---

## SCD2 snapshots

dbt snapshots implement Slowly Changing Dimension Type 2 (SCD2), a pattern for tracking how a row's attributes change over time. When a tracked column changes, the old row closes (gets a `dbt_valid_to` timestamp) and a new row opens (with `dbt_valid_to IS NULL`). The active record is always the one where `dbt_valid_to IS NULL`.

The snapshot here uses the `check` strategy on `risk_tier` and `risk_score`:

```sql
{% snapshot snp_churn_risk_scores %}
{{
    config(
        target_schema='snapshots',
        unique_key='account_id',
        strategy='check',
        check_cols=['risk_tier', 'risk_score'],
        invalidate_hard_deletes=True,
    )
}}
select * from {{ ref('mart_churn_risk_scores') }}
{% endsnapshot %}
```

After three weekly runs, acc_002's snapshot history looks like this:

| account_id | risk_tier | risk_score | dbt_valid_from | dbt_valid_to |
|---|---|---|---|---|
| acc_002 | MEDIUM | 63.8 | 2026-06-22 19:04 | 2026-06-29 19:04 |
| acc_002 | HIGH | 74.2 | 2026-06-29 19:04 | 2026-07-06 19:04 |
| acc_002 | HIGH | 76.1 | 2026-07-06 19:04 | NULL |
| acc_011 | LOW | 26.1 | 2026-06-22 19:04 | NULL |

acc_002 was MEDIUM, crossed into HIGH on Jun 29, stayed HIGH through Jul 6. The old rows are closed, the current row is open. Two HIGH records → two consecutive weeks at HIGH risk.

`invalidate_hard_deletes=True` closes rows for accounts that disappear from `mart_churn_risk_scores`, so accounts that churned or were deactivated don't leave orphan open records in the snapshot.

<div class="callout callout-tip">
<span class="callout-label">tip</span>
<p>The snapshot targets <code>target_schema</code> defined inside the snapshot block, not <code>+schema</code> from <code>dbt_project.yml</code>. If your snapshot ends up in the wrong schema, that's the mismatch to fix.</p>
</div>

---

## consecutive_high_weeks and first_alerted_at

Two derived columns join from the snapshot into `mart_churn_alerts`:

```sql
-- consecutive weeks at HIGH risk
datediff('week', snp.dbt_valid_from::date, current_date) + 1
    as consecutive_high_weeks

-- date of first HIGH alert
min(snp.dbt_valid_from::date) over (partition by snp.account_id)
    as first_alerted_at
```

`consecutive_high_weeks` reads from the active HIGH record (`risk_tier = 'HIGH'` and `dbt_valid_to IS NULL`). It resets naturally when an account drops out of HIGH and re-enters: the new record has a fresh `dbt_valid_from`, so the streak starts from 1 again. No manual reset logic needed; the SCD2 pattern handles it.

`first_alerted_at` is the earliest `dbt_valid_from` across all HIGH records for the account. It distinguishes a new risk from a chronic one. An account that's been HIGH for six weeks and first alerted three months ago is a very different situation from one that just crossed the threshold.

The final alert for this week:

| account_id | risk_tier | alert_priority | consecutive_high_weeks | first_alerted_at | days_to_renewal |
|---|---|---|---|---|---|
| acc_002 | HIGH | 2 — URGENT | 2 | 2026-06-29 | 9 |

Week 2 of HIGH, 9 days to renewal. This is the call that can't wait.

---

## The pipeline ordering trap

`dbt snapshot` is not included in `dbt run` or `dbt build`. It must be called explicitly, and it must run before any downstream model that joins to the snapshot.

```bash
dbt seed
dbt run
dbt snapshot          # must come before mart_churn_alerts
dbt run --select mart_churn_alerts
dbt test
```

`mart_churn_alerts` joins the snapshot to compute `consecutive_high_weeks` and `first_alerted_at`. If snapshot runs after the mart, the mart reads the previous week's snapshot state. The numbers are wrong and nothing errors. You just get quietly stale data.

<div class="callout callout-warn">
<span class="callout-label">watch out</span>
<p>The first snapshot run sets <code>dbt_valid_from = now()</code> for all records. Every HIGH account gets <code>consecutive_high_weeks = 1</code> regardless of actual history. The streak calculation becomes meaningful from week 2 onward. If you need to backfill history, you'll need to reconstruct it from your event log. The snapshot only tracks from the point you start running it.</p>
</div>

---

## check vs timestamp strategy

The `check` strategy compares named column values on each run. Any row where `risk_tier` or `risk_score` changed since the last snapshot run gets a new history record. It works without an `updated_at` column, which `mart_churn_risk_scores` doesn't have.

The `timestamp` strategy is more efficient at scale: it only processes rows where a specified `updated_at` column changed, rather than comparing field values for every row. If you add an `updated_at` column to the mart in production (which is worth doing), switch to timestamp. The history semantics stay the same; the performance at 100k+ accounts is meaningfully better.

<div class="callout callout-info">
<span class="callout-label">context</span>
<p><code>greatest()</code> tie-breaking in <code>top_risk_driver</code> is left-to-right: usage beats commercial beats support when scores are equal. That ordering is deterministic but may not match your business priority. If your CS team treats support escalation as always-top-priority, encode that explicitly in the CASE WHEN rather than relying on the implicit ordering.</p>
</div>

---

The scoring and alert pipeline is done. Part 5 puts it in front of CSMs with no BI tool, no server and no credentials: a single HTML file they open on their laptop.

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>Two-level aggregation isolates change blast radius.</strong> Sub-scores → components → final means a formula change affects exactly one layer and propagates cleanly upward without touching adjacent signals.</li>
<li><strong>Clamp sub-scores, not finals.</strong> <code>greatest(0, least(100, ...))</code> at the sub-score level means components and the final score are always in range — no guards needed at aggregation layers regardless of what formula iteration does to individual signals.</li>
<li><strong>top_risk_driver routes the conversation, not just the account.</strong> Same risk tier, different playbook. The column tells the CSM which script to run without requiring them to parse a scorecard.</li>
<li><strong>dbt snapshot is not part of dbt run.</strong> Call it explicitly, and call it before any downstream model that reads from it. Silent stale data is harder to debug than an explicit pipeline error.</li>
<li><strong>consecutive_high_weeks is a streak counter, not a cumulative count.</strong> It resets when an account exits and re-enters HIGH — new dbt_valid_from, fresh streak. That reset is the feature: a re-entry after improvement is a different conversation than unbroken deterioration.</li>
</ul>
</div>