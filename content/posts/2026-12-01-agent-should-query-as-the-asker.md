---
title: Your analytics agent should query as the person asking
date: 2026-12-01
published_at: '2026-12-01T09:06:28Z'
slug: agent-should-query-as-the-asker
description: A shared service account switches off row-level security for your analytics
  agent. Query as the asker, then fix the cache, eval and summary leaks.
tags:
- AI
- data-quality
read_time: 8
status: published
feature_image: ../assets/posts/agent-should-query-as-the-asker/cover.jpeg
feature_image_alt: 'Isometric hotel corridor at night: a person opens one glowing
  door with a key card while a large brass master key hangs on a hook marked with
  a database icon, its red shadow stretching across every other door.'
feature_image_caption: A key card opens one room. A shared agent account is the master
  key.
---

Ask your analytics agent for revenue by region. Then get a colleague who manages a different region to ask the same question. If you both get the same answer, the row-level security your team spent a quarter building isn't running for the agent.

The agent queries as one account, and that account can see everything.

<div class="post-brief">
<ul>
<li>One shared agent login reads every row any user could.</li>
<li>The obvious fix breaks caching, evals and summary tables.</li>
<li>Scheduled reports have no asker, so someone must choose an identity.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">context</span>
<p>Copper Kettle Coffee is a fictional coffee-shop chain in the US Pacific Northwest. The SQL below ran on PostgreSQL 16; the Snowflake, BigQuery and Databricks equivalents are linked at the end.</p>
</div>

---

## A master key with a friendly chat window

A hotel gives each guest a key card that opens one room. The cleaning crew carries a master key. Handing every guest the master key and asking them to only open their own door is how I keep seeing analytics agents set up.

Copper Kettle has a policy on `fct_store_sales`: you see the regions listed for you in `region_access`. Emma runs Oregon, Jake runs finance and sees everything.

```sql
ALTER TABLE marts.fct_store_sales ENABLE ROW LEVEL SECURITY;

CREATE POLICY region_scope ON marts.fct_store_sales
    FOR SELECT
    USING (
        region IN (
            SELECT ra.region
            FROM marts.region_access AS ra
            WHERE ra.user_name = current_user
        )
    );
```

I ran the same revenue-by-region query as three users. Emma got one row, Oregon. Jake got three. The agent, connected as `transformer`, also got three, so Emma, asking through the agent, saw Washington and California.

<img src="../assets/posts/agent-should-query-as-the-asker/same-query-three-users.png" alt="Three terminal panels running the same revenue-by-region SQL: as transformer and as jake they return California, Oregon and Washington; as emma only Oregon with $680,000.">

Why does `transformer` see everything? It built the table, so it owns it, and in Postgres [table owners bypass row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) unless you force it on. The account that runs dbt is the account that owns your marts, and it's the one people hand to an agent because "it already has access to everything". That's precisely the problem.

---

## Query as the asker, but don't forward their token

The fix is the key card: each question runs under the identity of the person who asked it, so the warehouse applies the same policies it applies to their dashboards.

The common shorthand is "pass the user's token through". Don't do that literally. The MCP security guidance calls token passthrough [an anti-pattern](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices) and says servers must not accept tokens that weren't issued for them. The token Emma's client sends to your agent server is for that server. To reach the warehouse, the server gets a separate token for the warehouse, issued for Emma, through the warehouse's own OAuth flow or a token exchange with your identity provider.

<figure>
<picture>
<source media="(max-width: 600px)" srcset="../assets/posts/agent-should-query-as-the-asker/identity-flow-mobile.svg">
<img src="../assets/posts/agent-should-query-as-the-asker/identity-flow.svg" alt="Two flows. Top: Emma and Jake both reach the agent, which queries as one owner account; the warehouse policy is skipped and both get all regions. Bottom: the agent receives a token for itself, obtains a warehouse token issued for the asker, and the warehouse applies the policy, returning only Oregon to Emma.">
</picture>
<figcaption>The agent decides what to ask. The warehouse decides what the asker may see.</figcaption>
</figure>

In Snowflake, that second token comes from [External OAuth](https://docs.snowflake.com/en/user-guide/oauth-ext-overview). Snowflake maps it to the user and to the role named in its scope, and the connector takes it directly:

```python
conn = snowflake.connector.connect(
    account=ACCOUNT,
    authenticator="oauth",
    token=warehouse_token_for_asker,
)
```

Row access policies, masking policies and grants now evaluate for Emma. Your agent code didn't learn any security rules. It stopped bypassing the ones you already had.

<div class="pull-quote">
The agent should decide what to ask. The warehouse should decide what the asker may see.
</div>

---

## The three bills the fix sends you

Querying as the asker is my default. It isn't free, and these three costs are where teams quietly fall back to the service account.

### 1. Your answer cache starts leaking

Most agents cache answers, or at least generated SQL plus results, by question text. Jake asks "October revenue by region", the answer is cached, Emma asks the same thing tomorrow and gets Jake's three regions from the cache. The warehouse never sees her query, so it never applies her policy.

Key the cache by who is allowed to see the result, not only by what was asked:

```python
key = sha256(f"{asker.user_id}|{normalized_sql}".encode()).hexdigest()
```

If your policies are purely role-based, keying by role instead of user gets more cache hits. If any policy looks up the individual, as `region_access` does, key by user.

### 2. Your evals stop having one right answer

"Revenue by region, October" now has a correct answer per person. An eval suite with one expected value either fails for everyone but finance, or, worse, someone "fixes" it by running evals as an admin, and then nothing tests the scoping. Write the persona into every case, and include a case that must come back empty (shown in a made-up harness format):

```yaml
- question: "Revenue by region, October 2026"
  as: emma
  expect: {Oregon: 680000}
- question: "Washington revenue, October 2026"
  as: emma
  expect: no_rows
```

### 3. Summary tables walk around the policy

This one surprised me most. Copper Kettle has a `monthly_total` view over the sales table. Emma queried it and got $2.70 million, the company total. Subtract her own $680,000 and she knows everyone else's revenue.

Postgres views [run with their owner's permissions](https://www.postgresql.org/docs/current/sql-createview.html) by default, so the policy saw `transformer` again. `ALTER VIEW ... SET (security_invoker = true)` fixed the view, and Emma got $680,000. A dbt `table` model of the same total can't be fixed that way: it was built from every row, and it has no region column left to filter on.

<img src="../assets/posts/agent-should-query-as-the-asker/summary-table-leak.png" alt="Emma queries monthly_total and sees $2,700,000; subtracting her Oregon revenue of $680,000 leaves $2,020,000 labelled as Washington and California, regions she was never granted.">

<div class="callout callout-warn">
<span class="callout-label">watch out</span>
<p><code>FORCE ROW LEVEL SECURITY</code> makes even the owner obey the policy. On Copper Kettle's table it returned zero rows to <code>transformer</code>, which would build every downstream model empty. Keep the build account out of the agent's hands instead.</p>
</div>

Keep the policy's column on every model an agent can read, and put the policy there too. A total with no grain left belongs to whoever may see every row.

---

## Reports with no asker

A Monday 8:00 summary posted to a channel has no person behind it. Treat it like a letter that gets forwarded around the office: write it for the least-trusted person who might read it. Someone has to choose its identity on purpose:

<div class="tradeoff-grid">
<div class="tradeoff-row header">
  <span class="tradeoff-cell">Situation</span>
  <span class="tradeoff-cell">Run as</span>
  <span class="tradeoff-cell">Why</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell">A person asks in chat</span>
  <span class="tradeoff-cell">That person</span>
  <span class="tradeoff-cell">Same rules as their dashboards</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell">Scheduled answer to a channel</span>
  <span class="tradeoff-cell">A role scoped to the least-privileged member</span>
  <span class="tradeoff-cell">Everyone who can read it may see it</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell">Data with no row or column policies</span>
  <span class="tradeoff-cell">A read-only service role is fine</span>
  <span class="tradeoff-cell">Nothing to bypass, simpler caching</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell">Agent builds or writes data</span>
  <span class="tradeoff-cell">Never the asker, never the owner</span>
  <span class="tradeoff-cell">Writes need their own reviewed role</span>
</div>
</div>

The read-only service role is the honest exception. If nobody's view of a schema differs, the whole question disappears, and a scoped role is simpler to cache and test. That role must not own the tables it reads.

If you want to see all of this running, [governed-analytics-mcp](https://github.com/PZawieja/governed-analytics-mcp) is a small MCP server on the same Copper Kettle data. It runs every question under the asker's Postgres role, keys its cache by user, refuses the summary table to anyone without every region, and fails CI if any persona eval leaks a number. Point it at the shared owner account instead and the same evals report 12 leaks out of 15.

**Try this at work:** run the two-colleague test from the top of this post, then check which account owns the tables your agent queries. If it's your dbt account, you have your answer.

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>A shared agent account skips your policies</strong>, and if it owns the tables, Postgres doesn't apply row security to it at all.</li>
<li><strong>Query as the asker with a warehouse token issued for them</strong>, never by forwarding the token the agent received.</li>
<li><strong>Key the answer cache by identity</strong>, by user if any policy looks up individuals.</li>
<li><strong>Give every eval case a persona</strong>, plus cases that must return nothing.</li>
<li><strong>Summary tables drop the column the policy needs</strong>, so keep the grain or the policy on every model the agent can read.</li>
<li><strong>Choose an identity for scheduled answers</strong>: the least-privileged reader, or a read-only role that owns nothing.</li>
</ul>
</div>

## Sources and version notes

Checked on 23 November 2026. Demo run on PostgreSQL 16.15; the current Postgres docs (19) describe the same owner and `BYPASSRLS` rules.

- [Row security policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) and [CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html) (`security_invoker`, PostgreSQL 15+)
- [MCP security best practices: token passthrough](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices) and [authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)
- [OAuth 2.0 Token Exchange, RFC 8693](https://datatracker.ietf.org/doc/html/rfc8693)
- Snowflake [External OAuth](https://docs.snowflake.com/en/user-guide/oauth-ext-overview), [row access policies](https://docs.snowflake.com/en/user-guide/security-row-intro) and [masking policies](https://docs.snowflake.com/en/user-guide/security-column-ddm-intro)
- BigQuery [row-level security](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro) and Databricks [row filters and column masks](https://docs.databricks.com/aws/en/tables/row-and-column-filters)

Which account is your analytics agent logged in as right now, and who owns the tables it reads?