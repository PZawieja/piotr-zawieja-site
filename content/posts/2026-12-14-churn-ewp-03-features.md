---
title: 'Building a Churn Early-Warning Platform, Part 3: Feature Engineering for B2B
  Churn'
date: 2026-12-14
slug: churn-ewp-03-features
description: You could track 50 signals. In practice 6–8 drive 90% of predictive power.
  Here is how to pick them — and one design decision I would reconsider.
tags:
- dbt
- AI
read_time: 9
status: published
feature_image: ../assets/posts/churn-ewp-03-features/cover.jpg
feature_image_alt: Miniature diorama of a long metal wall of pressure gauges and pipes
  on a concrete slab. Most gauges are covered with squares of cardboard; a small cluster
  in the middle stays uncovered and one of them glows gold. A worker on a wooden step
  ladder tapes cardboard over another gauge while a colleague with a clipboard watches.
feature_image_caption: Cover most of the dials. Watch the few that move first.
published_at: '2026-12-14T09:05:57Z'
---

Every signal you add to a churn model makes the dashboard look smarter and the score harder to trust.

You could track 50 of them: login count, session depth, page views, API calls, feature flags touched, support tickets filed, NPS responses, billing events, seat changes, contract amendments. Most analytics platforms will happily hand you all of them.

<div class="post-brief">
<ul>
<li>More churn signals usually add noise and false confidence.</li>
<li>Raw usage counts mislead you about big and small accounts alike.</li>
<li>Eight signals made the cut here, plus one placement I'd undo.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">series</span>
<p>Part 3 of <em>Building a Churn Early-Warning Platform</em>: Part 1: Architecture before SQL · Part 2: The account × week spine · Part 3: Feature engineering for B2B churn (this post) · Part 4: Scoring, alerts & history · Part 5: One file, no server · Part 6: When the ML model disagrees</p>
<p>Code: <a href="https://github.com/PZawieja/churn-early-warning-platform">github.com/PZawieja/churn-early-warning-platform</a></p>
</div>

When I built this pipeline, a handful of signals did nearly all the work. The rest added noise, maintenance and an illusion of precision. This post is how I picked the eight that made it in, and the one design decision I'd undo if I started over.

---

## Leading vs lagging indicators

The first filter is temporal. Not all signals tell you the same thing about *when* something is happening.

Lagging indicators confirm a problem after it's already visible: MRR dropped, seats were reduced, a cancellation request was filed. These are useful for reporting but useless for intervention. By the time you see them, the account has already decided.

Leading indicators show deterioration before the damage is done. Usage declining week-over-week, seat utilization falling below a threshold, severity-1 tickets starting to stack up. These fire 6–8 weeks before a renewal decision. That's the window where a CSM conversation can still change the outcome.

Explaining churn after the fact is a reporting job. Feature engineering here has one purpose: buy a CSM enough time to do something about it.

---

## WAU trend over raw WAU

Raw weekly active users is a bad signal on its own. An enterprise with 50 contracted seats and 30 WAU looks worse in absolute terms than a 5-seat startup with 4 WAU, yet the startup is at 80% utilization and the enterprise is in freefall. Raw counts are contaminated by account size.

The fix is the trend:

```sql
(wau_rolling_4w - wau_rolling_prev_4w) / nullif(wau_rolling_prev_4w, 0) as usage_trend_pct
```

This compares average WAU over the last 4 weeks against the 4 weeks before that. The signal is the 51% drop. The absolute 4.5 WAU says very little. An account going from 9.2 to 4.5 is telling you something. An account that's always been at 4.5 is telling you something very different.

This calculation is only reliable because we built the account × week spine in Part 2. Rolling windows on event-aggregated data have gaps. Rolling windows on a complete spine have exactly 4 rows per 4-week window, every time.

---

## active_user_ratio: utilization, not activity

`wau` tells you how many users are active. `active_user_ratio` tells you what fraction of *contracted* capacity is being used:

```sql
wau / nullif(seats_contracted, 0) as active_user_ratio
```

acc_002 has 3 WAU. That's the same number as a 3-seat account. But acc_002 contracted 20 seats. That's 15% utilization: 17 seats paid for and never opened. The conversation with that account is not "your usage is a bit low". It is "17 of your 20 licenses went unused this week."

The ratio makes the under-adoption visible in a way the raw count never does. A CSM who sees `active_user_ratio: 0.15` immediately knows this is an adoption problem, not a product problem.

---

## days_to_renewal: urgency, not health

Days to renewal doesn't belong in the risk score. It belongs in the alert priority.

The distinction matters. Risk score measures account health — is this account engaged, paying, supported? Renewal date measures urgency: how much time do we have to act? These are separate dimensions that compose rather than combine.

```sql
case
    when risk_tier = 'HIGH' and days_to_renewal <= 14 then 1  -- CRITICAL
    when risk_tier = 'HIGH' and days_to_renewal <= 30 then 2  -- URGENT
    when risk_tier = 'HIGH' then 3
    when risk_tier = 'MEDIUM' and days_to_renewal <= 90 then 4  -- WATCH
end as alert_priority
```

An account at `risk_score: 72` with 120 days to renewal is concerning but not urgent. There's time for a re-engagement campaign, a QBR, an expanded support engagement. The same score with 9 days to renewal is a call that happens today.

If you mix renewal urgency into the score itself, you get accounts that appear high-risk only because of a calendar artifact, not because their health is actually deteriorating. Keep them separate.

---

## P1/P2 ticket volume: the signal most teams underweight

<div class="pull-quote">Total ticket count is a bad signal. A high-volume account filing lots of P3 bugs might be your most engaged power user. Severity-filtered count is the real predictor.</div>

`p1_p2_tickets_30d` counts severity-1 and severity-2 tickets opened in the last 30 days. The rationale: a P1 means something is broken badly enough that someone escalated through your support triage to the highest severity level. Multiple P1s in a month means something is *consistently* broken. Accounts dealing with repeated critical failures don't renew. Anger is rarely the reason; they simply can't build reliable workflows on your product.

Total ticket count inverts this. High ticket volume can mean your power users are deeply engaged and actively reporting minor issues. Filtering to severity tells you the signal you actually want: is this account experiencing production-level problems?

The ML model in Part 6 confirmed this with some force. `p1_p2_tickets_30d` ranked as the strongest predictor by logistic regression coefficient — above WAU trend, above active_user_ratio. The rule-based model gave support signals only 25% weight. The data says that was too low.

```sql
count(*) filter (where severity in ('P1', 'P2') and created_at >= current_date - 30)
    as p1_p2_tickets_30d
```

<div class="callout callout-warn">
<span class="callout-label">watch out</span>
<p><code>p1_p2_tickets_30d</code> will be NULL for accounts with no tickets — not 0. NULL propagates silently through scoring formulas (NULL * 0.25 = NULL, not 0). COALESCE every aggregated feature after a left join, or your support score will be NULL for your best accounts.</p>
</div>

---

## The design decision I'd reconsider

`seat_contracted_ratio` is effectively the same metric as `active_user_ratio`: both measure utilization against contracted capacity. It lives in `int_account_billing_signals` because `seats_contracted` is a contract attribute. But computing it requires `distinct_active_users_this_week` from `stg_product_events`. That's usage logic inside a billing model.

The trade-off I made: semantic co-location (it lives near the contract data) at the cost of architectural cleanliness (product event data crosses into a billing model). It works, but it creates a dependency that's easy to miss when you're looking at the billing model in isolation.

If I were building this again, I'd put it in `int_churn_features`, the join layer where all the signal families come together. Cross-signal calculations belong in the model whose entire purpose is combining signals. That's where the dependency is explicit and expected.

---

## Flags vs continuous signals

Two features in the final feature set are boolean rather than continuous:

<div class="ts-block">
<div class="ts-row">
  <span class="ts-label">is_zero_usage_week</span>
  <span class="ts-desc">True when WAU = 0 for the current week. Loses granularity but is directly actionable — "this account had no activity at all this week" is a cleaner alert condition than "wau_rolling_4w = 0.3".</span>
</div>
<div class="ts-row">
  <span class="ts-label">is_in_renewal_window</span>
  <span class="ts-desc">True when days_to_renewal ≤ 90. Used in alert priority calculation. A binary flag is sufficient here because the graduation (90-day vs 30-day vs 14-day) is captured in the alert_priority tiers, not in the feature itself.</span>
</div>
</div>

Continuous signals give the scoring model more to work with. But flags are simpler to audit, simpler to explain to a CSM, and simpler to test. The right choice depends on whether the granularity is actually useful downstream. For these two, it isn't.

---

## What the signals look like in practice

`int_churn_features` for three accounts with very different trajectories:

| signal | acc_001 (healthy) | acc_002 (at risk) | acc_011 (critical) |
|---|---|---|---|
| wau_rolling_4w | 11.8 | 4.5 | 2.5 |
| usage_trend_pct | +12% | −51% | −86% |
| active_user_ratio | 0.74 | 0.15 | 0.08 |
| distinct_features_used | 8 | 3 | 1 |
| days_since_last_event | 1 | 2 | 9 |
| days_to_renewal | 180 | 16 | 45 |
| p1_p2_tickets_30d | 0 | 1 | 0 |
| had_payment_failure_30d | false | false | false |
| is_in_renewal_window | false | true | false |

acc_002 and acc_011 look similarly bad in absolute usage numbers, but they're different problems. acc_011 has collapsed engagement (one feature used, 86% WAU drop, 9 days since last login), but 45 days before renewal. There's still time. acc_002 is more moderate in its decline but is 16 days from renewal with a P1 ticket on record and only 3 of 20 contracted seats active. That's a commercial conversation happening this week, not next month.

The CSM call for each account is completely different. acc_011 needs a re-engagement conversation: who's the internal champion, what's changed, can we do a product training? acc_002 needs a renewal conversation: what's the blocker on seat adoption, what does the CSM need to offer to get the deal signed? The `top_risk_driver` column (introduced in Part 4) is what tells the CSM which playbook to run without requiring them to parse 8 numbers themselves.

<div class="callout callout-tip">
<span class="callout-label">tip</span>
<p>Write your feature descriptions in <code>schema.yml</code> for a future LLM reader, not a human one. "wau: weekly active users" is useless to an analytics agent. "wau: count of distinct user_ids who triggered any product_event in the Monday–Sunday window for this account, normalized to the account × week grain from the spine" is what it needs to query correctly. The description field is your cheapest documentation investment.</p>
</div>

---

The full feature set goes into `int_churn_features`, one row per account for the current week. Part 4 covers what happens next: how to turn these 8 signals into a single score any PM can audit, why the two-level aggregation pattern is worth the extra model, and how SCD2 snapshots give the pipeline the memory a weekly score can never have on its own.

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>WAU trend over raw WAU.</strong> The relative change removes size bias. An account dropping from 9.2 to 4.5 WAU is signalling something an account that's always been at 4.5 isn't.</li>
<li><strong>Utilization ratio makes seat data meaningful.</strong> 3 of 20 contracted seats active is a fundamentally different situation from 3 of 5 — the ratio is what surfaces the difference.</li>
<li><strong>Keep urgency and health separate.</strong> days_to_renewal belongs in alert priority, not the risk score. Mixing them conflates a calendar artifact with actual account deterioration.</li>
<li><strong>Filter support signals by severity.</strong> Total ticket count rewards power users. P1/P2 volume in the last 30 days is the actual predictor — and it turned out to be the strongest one in the dataset.</li>
<li><strong>Cross-signal calculations belong in the join layer.</strong> If computing a feature requires data from two separate signal models, put it in <code>int_churn_features</code>, not inside either source model.</li>
</ul>
</div>