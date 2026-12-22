---
title: You don't need four agents to answer one revenue question
date: 2026-12-22
published_at: '2026-12-22T09:06:06Z'
slug: one-analytics-agent-not-a-team
description: 'Router, SQL writer, reviewer, narrator: a team of agents loses context
  at every handoff. When one agent wins, and when parallel agents earn their tokens.'
tags:
- AI
read_time: 7
status: published
---

Splitting an analytics agent into a router, a SQL writer, a reviewer and a narrator looks like good engineering. It's the telephone game with a token bill. Every handoff passes a summary, and the detail that decides whether the number is right is usually the one that doesn't survive the summary.

I think most data teams building multi-agent setups for questions like "what was Q3 revenue?" would get better answers from one agent with a good contract, at a fraction of the tokens.

<div class="post-brief">
<ul>
<li>Agent teams drop constraints at handoffs, and nobody downstream notices.</li>
<li>Published numbers put multi-agent runs at roughly 15 times chat tokens.</li>
<li>There's a real use for several agents, and it isn't Q&amp;A.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">context</span>
<p>Hafenkraft is a fictional Hamburg industrial-parts distributor, and the handoff trace below is illustrative, not a measured run. The token figures come from Anthropic's published write-up of its own multi-agent system.</p>
</div>

---

## The constraint that didn't make the handoff

A Hafenkraft controller asks: "What was net revenue for DACH in Q3, excluding intercompany sales? Our Swiss entity books transfers to Hamburg as revenue."

The team of agents does its job. The router classifies it as a revenue question and hands the SQL writer a task: *"Q3 net revenue, DACH region."* The SQL writer produces a correct query for that task. The reviewer checks that the SQL runs and the joins are sound, and approves. The narrator writes a confident paragraph.

The intercompany exclusion was in the controller's second sentence. It never reached the agent that wrote the `WHERE` clause.

<img src="../assets/posts/one-analytics-agent-not-a-team/handoff-trace.png" alt="Four-step agent trace: the user question mentions excluding intercompany sales; the router's handoff to the SQL writer says only 'Q3 net revenue, DACH region'; the SQL has no intercompany filter; the reviewer approves because the SQL is valid; the narrator reports €48.2M, which includes €6.1M of intercompany transfers.">

Nobody did anything wrong in their own box. The reviewer can only check what it was shown, and it was shown the SQL, not the original question. Each agent got a summary of the conversation, never the conversation itself.

That's the first principle in Cognition's [Don't build multi-agents](https://cognition.com/blog/dont-build-multi-agents): share full context and full traces, not just messages. Their second applies too: actions carry implicit decisions. When the router wrote the handoff, it decided intercompany didn't matter, without knowing that's what it decided.

---

## You pay for the team even when it's right

Each agent in a team needs its own context: the schema, the metric definitions, the conversation so far, or a summary of it. That's paid again for every agent, and paid again whenever one asks another a question.

Anthropic measured this on their research system. Their [write-up](https://www.anthropic.com/engineering/multi-agent-research-system) says agents use about 4× the tokens of a chat, and multi-agent systems about 15×.

<img src="../assets/posts/one-analytics-agent-not-a-team/token-multiplier.png" alt="Bar chart of tokens relative to a chat interaction, from Anthropic's published research-system data: chat 1x, single agent about 4x, multi-agent system about 15x.">

Their system was worth it for them: it beat a single agent by 90.2% on their internal research eval. But look at what it was doing. Broad research, many independent searches running in parallel. The same post says domains where all agents must share the same context, or with many dependencies between steps, aren't a good fit today.

A revenue question is the opposite of broad research. It's one narrow chain where every step depends on the last, and where one dropped word changes the answer.

<div class="pull-quote">
A team of agents is a summary of a summary. Revenue questions die in the summaries.
</div>

---

## One agent, one contract, one context

The single-agent version looks boring. One model, three or four tools (list metrics, query a metric, run read-only SQL, show lineage), and a contract that says which metric answers which question. The controller's whole message stays in its context from the first token to the last.

Think of a good analyst taking the question themselves instead of forwarding it to three colleagues. They might be slower at any single step. They still don't lose the second sentence.

<figure>
<picture>
<source media="(max-width: 600px)" srcset="../assets/posts/one-analytics-agent-not-a-team/context-handoffs-mobile.svg">
<img src="../assets/posts/one-analytics-agent-not-a-team/context-handoffs.svg" alt="Top: a chain of four agents, router, sql_writer, reviewer and narrator, each with a bar showing how much of the original question it sees, shrinking from the whole question to the result only. Bottom: one analytics agent whose bar stays full, with optional read-only subagents that receive the full question and return short findings.">
</picture>
<figcaption>In a chain, each agent sees less than the one before. One agent keeps the whole question.</figcaption>
</figure>

What people want from the extra agents, you can get without the handoffs:

- **"A reviewer catches mistakes."** Run the check as a step in the same agent, with the original question in context. Better still, make it code: a governed metric that excludes intercompany sales by definition, so the `WHERE` clause isn't the model's job. My post on [giving the agent a contract](analytics-agent-semantic-contract.html) covers that.
- **"A router picks the right specialist."** Tool descriptions and server instructions already do this inside one agent.
- **"Specialists have smaller prompts."** Load reference material on demand instead of splitting the agent.

---

## Where several agents do earn their tokens

Multi-agent isn't wrong. It's a tool for a different job. Use it when the work is wide, independent and read-only, and when a lead agent can merge the results:

<div class="decision-tree">
<p class="decision-tree-title">One agent or several</p>
<div class="decision-step">
  <span class="decision-q">One question, steps depend on each other</span>
  <span class="decision-a"><strong>One agent</strong>: revenue, churn, "why did X drop"</span>
</div>
<div class="decision-step">
  <span class="decision-q">Many independent checks of the same shape</span>
  <span class="decision-a"><strong>Parallel workers</strong>: audit 40 dashboards, document 300 models</span>
</div>
<div class="decision-step">
  <span class="decision-q">Several unrelated hypotheses for one anomaly</span>
  <span class="decision-a"><strong>Parallel workers</strong>, each with the full question, reporting evidence back</span>
</div>
<div class="decision-step">
  <span class="decision-q">Exploration that would flood the main context</span>
  <span class="decision-a"><strong>A subagent</strong> that reads the logs and returns a short finding</span>
</div>
</div>

The last row is where most data teams already use more than one agent without calling it that. Claude Code's [subagents](https://code.claude.com/docs/en/sub-agents) each run in their own context window, so a subagent can grep through a hundred model files and hand back three lines. That's context isolation, not a team: the lead keeps the full question and makes every decision.

Two rules make the parallel cases work. Give every worker the original request, not the lead's paraphrase of it. And keep workers read-only, so their actions can't carry conflicting decisions into your warehouse.

**Try this at work:** if you run a multi-agent setup, log the exact text each agent receives for ten real questions. Mark every constraint from the user's question that's missing downstream. If you find one, you've found your next wrong answer.

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>Handoffs pass summaries</strong>, and the constraint that decides the number is often what the summary drops.</li>
<li><strong>A reviewer can only check what it's shown</strong>; without the original question it approves valid SQL for the wrong task.</li>
<li><strong>Teams multiply tokens</strong>: Anthropic reports about 4× chat tokens for an agent and 15× for a multi-agent system.</li>
<li><strong>Narrow, dependent questions want one agent</strong> with a semantic contract that puts business rules in code.</li>
<li><strong>Wide, independent, read-only work earns parallel agents</strong>, each given the full original request.</li>
<li><strong>Subagents for exploration are context isolation</strong>, not a team: the lead keeps the question and every decision.</li>
</ul>
</div>

## Sources and version notes

Checked on 23 November 2026. The Hafenkraft trace is an illustration of the failure pattern, not a benchmark.

- Anthropic, [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (June 2025): token multipliers, 90.2% result, poor-fit domains
- Anthropic, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (December 2024): start with the simplest solution; orchestrator-workers and parallelization patterns
- Cognition, [Don't build multi-agents](https://cognition.com/blog/dont-build-multi-agents) (June 2025): share full context; actions carry implicit decisions
- Claude Code [subagents](https://code.claude.com/docs/en/sub-agents)

Which constraint in your users' questions would your agent pipeline drop first?