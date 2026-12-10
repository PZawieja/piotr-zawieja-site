---
title: Your AI coding bill is a dataset. Query it.
date: 2026-12-10
published_at: '2026-12-10T09:05:51Z'
slug: claude-code-logs-in-duckdb
description: Load Claude Code's local session logs into DuckDB, avoid the double-counting
  trap, and see which habits drive your token spend.
tags:
- AI
read_time: 7
status: published
---

Most of what an AI coding agent costs is the model rereading what it already knows. In my own Claude Code logs, 98% of input tokens were cache reads, and rereading context made up about 80% of the list-price cost. The code it wrote, the output, was the other 20%.

I didn't install a dashboard to find that out. The logs are JSON files on your laptop, and DuckDB reads JSON.

<div class="post-brief">
<ul>
<li>Your agent's cost is mostly context, not the code it writes.</li>
<li>The obvious SUM over the logs counts most tokens twice.</li>
<li>Three short queries show which habits to change first.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">context</span>
<p>The figures come from a few weeks of my own Claude Code sessions on one laptop, priced at Claude Opus 5.5 API list prices. On a Pro or Max plan you don't pay per token, but the same heavy sessions use up your plan's limits faster.</p>
</div>

---

## Every call resends the whole conversation

A model has no memory between calls. Each time Claude Code asks it for the next step, it sends everything again: the system prompt, your `CLAUDE.md`, tool definitions, every file it has read, every command output, and the conversation so far.

Prompt caching makes the repeated part cheap. On Opus 5.5 a cache read costs 5% of the normal input price. But it's paid on every call, and the conversation keeps growing.

Think of a taxi that, at each new stop, drives the whole route again from your front door. At a heavy discount, but every time.

<figure>
<picture>
<source media="(max-width: 600px)" srcset="../assets/posts/claude-code-logs-in-duckdb/context-reread-mobile.svg">
<img src="../assets/posts/claude-code-logs-in-duckdb/context-reread.svg" alt="Stacked bars for five consecutive calls in one session. Each bar holds a growing cached prefix read again, a small new cache write and a thin output slice; by call five the reread prefix is most of the bar.">
</picture>
<figcaption>Each call pays to reread everything before it. Output is the thin slice on top.</figcaption>
</figure>

In my logs, the median context per call was 85,000 tokens in a session's first 20 calls, 167,000 by calls 21 to 100, and 221,000 after that. Each late call rereads two and a half times as much as an early one.

---

## Load the logs, and count each call once

Claude Code keeps one JSONL file per session under `~/.claude/projects/<project>/`. JSONL means one JSON object per line. The lines include your prompts, tool results and the model's replies. Replies carry a `usage` block with four token counts.

The trap: one model reply is written as several lines, one per content block (text, a tool call, thinking), and every line repeats the same `usage`. In my files, 11,603 reply lines held 5,459 actual API calls. A naive `SUM` overstated cost 2.29 times. Deduplicate by `message.id`:

```sql
CREATE OR REPLACE VIEW claude_calls AS
WITH lines AS (
    SELECT json AS j
    FROM read_json_objects(
        '~/.claude/projects/*/*.jsonl'
        , format = 'newline_delimited'
        , ignore_errors = true
    )
)

SELECT DISTINCT ON (j->'message'->>'id')
    j->'message'->>'id' AS message_id
    , j->>'sessionId' AS session_id
    , j->>'cwd' AS project_dir
    , (j->>'timestamp')::TIMESTAMP AS called_at
    , j->'message'->>'model' AS model
    , (j->'message'->'usage'->>'input_tokens')::BIGINT AS input_tokens
    , (j->'message'->'usage'->>'cache_read_input_tokens')::BIGINT AS cache_read_tokens
    , (j->'message'->'usage'->>'cache_creation_input_tokens')::BIGINT AS cache_write_tokens
    , (j->'message'->'usage'->>'output_tokens')::BIGINT AS output_tokens
FROM lines
WHERE (j->>'type') = 'assistant'
    AND (j->'message'->>'model') <> '<synthetic>'
ORDER BY message_id, called_at;
```

The parentheses around the arrow expressions aren't decoration: without them DuckDB bound the comparison first and I got a cast error. `<synthetic>` marks messages Claude Code writes itself, with no API call behind them.

<div class="callout callout-warn">
<span class="callout-label">watch out</span>
<p>Claude Code deletes session files older than <code>cleanupPeriodDays</code>, 30 days by default. Raise it in your settings or copy the folder somewhere before you want a quarter of history.</p>
</div>

---

## Three questions worth asking

**Where does the money go?** Price each token type. Writes in my logs were all one-hour cache writes, which cost twice the input price, so that's the rate below. Check `usage.cache_creation` in your own files: five-minute writes cost 1.25 times.

```sql
WITH prices (model, input_usd, cache_read_usd, cache_write_usd, output_usd) AS (
    VALUES
        ('claude-opus-5-5', 4.00, 0.20, 8.00, 20.00)
        , ('claude-sonnet-5-5', 2.00, 0.10, 4.00, 10.00)
)

SELECT
    SUM(c.input_tokens * p.input_usd) / 1e6 AS input
    , SUM(c.cache_read_tokens * p.cache_read_usd) / 1e6 AS cache_read
    , SUM(c.cache_write_tokens * p.cache_write_usd) / 1e6 AS cache_write
    , SUM(c.output_tokens * p.output_usd) / 1e6 AS output
    , COUNT(*) FILTER (WHERE p.model IS NULL) AS calls_without_price
FROM claude_calls AS c
LEFT JOIN prices AS p
    ON c.model = p.model;
```

Keep the last column. On my logs it reported 403 calls from models missing from the price table, which an `INNER JOIN` would have quietly dropped.

<img src="../assets/posts/claude-code-logs-in-duckdb/cost-split.png" alt="Bar chart of list-price cost by token type from the author's logs: cache reads 47.6 percent, cache writes 32.1 percent, output 20.3 percent, uncached input under 0.1 percent; a note says 98.3 percent of input tokens were cache reads.">

**Does context grow during a session?** Number each call within its session and take the median context per band. That's where the 85,000 → 221,000 figures came from:

```sql
SELECT
    CASE
        WHEN call_no <= 20 THEN '1-20'
        WHEN call_no <= 100 THEN '21-100'
        ELSE '101+'
    END AS calls_into_session
    , MEDIAN(input_tokens + cache_read_tokens + cache_write_tokens) AS median_context
FROM (
    SELECT
        *
        , ROW_NUMBER() OVER (PARTITION BY session_id ORDER BY called_at) AS call_no
    FROM claude_calls
)
GROUP BY ALL
ORDER BY MIN(call_no);
```

**Which project costs most?** Group the first query by `project_dir` or by `called_at::DATE`. That's the question no ready-made tool will answer the way your team asks it, and the reason to own the SQL.

<div class="pull-quote">
You're not paying for the code. You're paying for the model to reread your session before every line of it.
</div>

---

## What to change, by which bar it shrinks

The Claude Code [cost docs](https://code.claude.com/docs/en/costs) list the levers. Here's what each one does to the split above:

<div class="tradeoff-grid">
<div class="tradeoff-row header">
  <span class="tradeoff-cell">Habit</span>
  <span class="tradeoff-cell">What it shrinks</span>
  <span class="tradeoff-cell">When</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell"><code>/clear</code> between unrelated tasks</span>
  <span class="tradeoff-cell">Reads and writes: the next task starts small</span>
  <span class="tradeoff-cell">Every task switch</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell"><code>/compact</code> with a focus</span>
  <span class="tradeoff-cell">Reads: history becomes a summary</span>
  <span class="tradeoff-cell">Long task, still the same goal</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell">Subagents for exploration</span>
  <span class="tradeoff-cell">Reads: search output stays in their context</span>
  <span class="tradeoff-cell">Grepping, reading many files, long logs</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell">A short <code>CLAUDE.md</code>, fewer MCP tools</span>
  <span class="tradeoff-cell">The prefix every call rereads</span>
  <span class="tradeoff-cell">Once; check with <code>/context</code></span>
</div>
</div>

Output is the bar people try to cut ("be concise"), and in my data it was the smallest one that mattered.

---

## When not to build this

- **You just want a number.** `/usage` (alias `/cost`) shows the current session, and community tools such as ccusage summarise these same files. Build your own when you have your own questions.
- **You're a team.** Don't collect JSONL from laptops. Claude Code exports OpenTelemetry metrics (`claude_code.token.usage` with a `type` of input, output, cacheRead or cacheCreation, and `claude_code.cost.usage`) once you set `CLAUDE_CODE_ENABLE_TELEMETRY=1`.
- **The file format is internal.** My files held 25 record types, most undocumented. Pin your parsing to the four `usage` fields and expect to adjust.
- **The dollars are list-price estimates**, not an invoice, and on a subscription they're a way to compare habits, not money you spent.

**Try this at work:** run the view and the growth query on your own folder. If your late-session median is more than double your early one, try `/clear` between tasks for a week and run it again.

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>Context is the cost</strong>: cache reads and writes were about 80% of my list-price spend, output about 20%.</li>
<li><strong>Every call rereads the whole session</strong>, so late calls in a long session cost more than early ones.</li>
<li><strong>Deduplicate by <code>message.id</code></strong>: reply lines repeat their usage, and a naive sum overstated my cost 2.29 times.</li>
<li><strong>Keep a missing-price check</strong> in the cost query, so new models don't vanish from the totals.</li>
<li><strong>Clear, compact and delegate</strong> shrink the bars that matter; "be concise" shrinks the one that doesn't.</li>
<li><strong>Use OpenTelemetry for a team</strong>, local logs for your own questions, and raise <code>cleanupPeriodDays</code> before you need history.</li>
</ul>
</div>

## Sources and version notes

Checked on 23 November 2026. Queries run with DuckDB on my own logs; the transcript format is not a documented interface.

- Claude Code [costs](https://code.claude.com/docs/en/costs) (levers, `/usage`, cost estimates) and [monitoring usage](https://code.claude.com/docs/en/monitoring-usage) (OpenTelemetry metrics)
- [The .claude directory](https://code.claude.com/docs/en/claude-directory) (session files, `cleanupPeriodDays` default 30)
- Anthropic [pricing](https://platform.claude.com/docs/en/about-claude/pricing) and [prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) (cache reads at 0.05× input on Opus 5.5 and Sonnet 5.5, one-hour writes at 2×)
- DuckDB [JSON loading](https://duckdb.org/docs/stable/data/json/loading_json)

What share of your agent's tokens do you think are rereads, and what does your own folder say?