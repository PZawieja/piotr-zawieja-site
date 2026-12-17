---
title: Your MCP server should ship its own instructions
date: 2026-12-17
published_at: '2026-12-17T09:05:56Z'
slug: mcp-server-ships-its-instructions
description: 'Metric rules pasted into every agent''s prompt drift apart. Ship them
  with your data MCP server: instructions, tool descriptions, resources and code.'
tags:
- AI
read_time: 7
status: published
---

If the rule "a paused subscription is not churn" lives in your agent's system prompt, it lives in one agent. The second team that connects to your data writes its own prompt, without that rule, and reports a different churn number by Friday.

The rule belongs to the data, so ship it with the server that serves the data. MCP has a field for exactly that, and it's optional, so it's easy to never fill in.

<div class="post-brief">
<ul>
<li>Metric rules copied into every client's prompt drift within weeks.</li>
<li>Agents now load tool details lazily, so tool docstrings may arrive late.</li>
<li>Four places on the server, each for a different kind of rule.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">context</span>
<p>Velora is a fictional Berlin e-bike subscription company. The server below is a FastMCP project I built for this post; the outputs are from running it with the official MCP Python SDK and with Claude Code.</p>
</div>

---

## A rule in a prompt is a rule in one place

Velora's governed metrics include `monthly_churn_rate`: subscriptions cancelled in the month divided by subscriptions active on the first day. Riders who pause for winter aren't churn, and neither is a rider who swaps a broken bike, even though the swap creates a new subscription row.

The analytics team's agent knows this because someone wrote it into its prompt. Finance's agent, built later in a different tool, connects to the same MCP server and doesn't. Ask both about October churn and you get two numbers, both "from the governed layer".

Think of a rental bike that comes with its manual in the basket. Whoever rents it gets the manual. You don't have to hope each rider read the city's website first.

---

## Four places on the server, four kinds of rule

An MCP server can hand a client four things, and each suits a different rule:

<figure>
<picture>
<source media="(max-width: 600px)" srcset="../assets/posts/mcp-server-ships-its-instructions/rule-placement-mobile.svg">
<img src="../assets/posts/mcp-server-ships-its-instructions/rule-placement.svg" alt="Diagram of an MCP server with four compartments and where each reaches the agent: instructions, always in the system prompt; tool descriptions, loaded when the tool is; resources, read on demand; server code, enforced on every call regardless of what the model read.">
</picture>
<figcaption>The further down, the less you depend on the model having read it.</figcaption>
</figure>

**Instructions** are a string the server sends once, in its reply to the client's first message (`initialize`). They suit rules that span tools: which tool to call first, which metric answers which question. They're short because they ride along in every prompt.

**Tool descriptions** say how to call one tool: what the arguments mean and what comes back.

**Resources** are documents the server exposes by URI, such as full metric definitions with owners and edge cases. The spec calls them "application-driven": the client decides whether and when the model sees them.

**Server code** is the only place a rule is enforced. Everything above is advice a model may skip.

Velora's server with all four, in FastMCP:

```python
from fastmcp import FastMCP

METRICS = {
    "active_subscriptions": "Active on the last day of the month. Paused is not active.",
    "monthly_churn_rate": "Cancelled in the month / active on the first day. Pauses and bike swaps are not churn.",
    "mrr_eur": "Monthly plan price in EUR for subscriptions active on the last day.",
}

mcp = FastMCP(
    "velora-metrics",
    instructions=(
        "Velora's governed subscription metrics. "
        "Call list_metrics before answering any business question and use only those metric names. "
        "Churn questions use monthly_churn_rate: a paused subscription or a bike swap is not churn. "
        "Never compute a metric from raw tables; if no metric fits, say so."
    ),
)


@mcp.tool
def list_metrics() -> dict[str, str]:
    """List governed metrics with their one-line definitions."""
    return METRICS


@mcp.tool
def query_metric(metric: str, month: str) -> dict:
    """Return one governed metric for a month (YYYY-MM). Only names from list_metrics are accepted."""
    if metric not in METRICS:
        raise ValueError(
            f"Unknown metric {metric!r}. Call list_metrics and pick one of: {', '.join(METRICS)}"
        )
    return {"metric": metric, "month": month, "value": run_governed_query(metric, month)}


@mcp.resource("metrics://definitions")
def definitions() -> str:
    """Full metric definitions, edge cases and owners."""
    return load_definitions_doc()
```

`run_governed_query` and `load_definitions_doc` stand in for your semantic layer and your docs. The error message matters as much as the check: it tells the agent what to do next instead of just saying no.

<div class="pull-quote">
A prompt rule lives in one agent. A server rule reaches every agent that connects.
</div>

---

## What actually reaches the client

I connected to the server with the official MCP Python SDK, as any client would, and printed what came back:

<img src="../assets/posts/mcp-server-ships-its-instructions/initialize-output.png" alt="Terminal output from an MCP client: protocolVersion 2025-11-25, the instructions string, two tools with their descriptions, the metrics://definitions resource, and a call to query_metric with metric 'churn' returning isError True with the message listing the three valid metric names.">

Then I pointed Claude Code at the same server and asked it, without calling tools, whether anything from the server was in its system prompt. It quoted the instructions word for word, under a heading `# MCP Server Instructions`, subsection `## velora-metrics`.

That matters more than it sounds. Claude Code now loads MCP tools lazily by default: with [tool search](https://code.claude.com/docs/en/mcp), the model sees tool names first and fetches full schemas when it needs them. So the docstring of `query_metric` may not be in context when the model decides how to answer. The instructions are. In my own sessions with deferred tools, the server instructions section was there from the first message.

So "call `list_metrics` first" goes in instructions, because it has to be known before any tool is picked.

---

## What goes where

<div class="tradeoff-grid">
<div class="tradeoff-row header">
  <span class="tradeoff-cell">Rule</span>
  <span class="tradeoff-cell">Put it in</span>
  <span class="tradeoff-cell">Why</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell">Which tool first, which metric for which question</span>
  <span class="tradeoff-cell">Instructions</span>
  <span class="tradeoff-cell">Needed before any tool is chosen</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell">Argument formats, what a result means</span>
  <span class="tradeoff-cell">Tool description</span>
  <span class="tradeoff-cell">Needed only when calling that tool</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell">Full definitions, owners, history</span>
  <span class="tradeoff-cell">Resource</span>
  <span class="tradeoff-cell">Too long for every prompt</span>
</div>
<div class="tradeoff-row">
  <span class="tradeoff-cell">Valid metric names, row limits, who may see what</span>
  <span class="tradeoff-cell">Server code</span>
  <span class="tradeoff-cell">Must hold even if the model ignores everything</span>
</div>
</div>

My rule of thumb: if breaking it produces a wrong number, enforce it in code *and* say it in instructions. The code stops the bad call; the instruction saves the wasted round trip.

---

## Where this breaks

- **Instructions are optional for clients.** The spec shows the field in an example and says nothing about what clients must do with it. Claude Code uses them; check every other client your team connects before relying on them.
- **They cost tokens in every conversation.** Keep them to a few sentences. Long reference text belongs in a resource.
- **Instructions from a server you don't control are untrusted text** sitting in your system prompt. It's the same risk as [prompt injection through warehouse data](warehouse-prompt-injection-analytics-agents.html), so only connect servers you'd let edit your prompt.
- **This is moving.** The current spec revision is 2026-07-28, and an MCP working group is defining "Skills over MCP" for richer, structured workflow instructions. Instructions plus code work today; watch that space for the next step.

**Try this at work:** list every rule your team's agent prompt states about metrics. Move each one to the server: instructions, description, resource or code. Then delete it from the prompt and ask the agent the same question.

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>Rules belong to the data</strong>, so ship them with the MCP server instead of copying them into every client's prompt.</li>
<li><strong>Instructions carry cross-tool rules</strong> and, in Claude Code, sit in the system prompt even when tool schemas load lazily.</li>
<li><strong>Tool descriptions explain one tool</strong>; resources hold the long reference the model reads on demand.</li>
<li><strong>Only server code enforces</strong>: reject invalid calls with an error that says what to do instead.</li>
<li><strong>Keep instructions short and trusted</strong>: they cost tokens in every conversation and act like prompt text.</li>
</ul>
</div>

## Sources and version notes

Checked on 23 November 2026. Built with FastMCP 4.2.5 and the MCP Python SDK 2.3.0 (negotiated protocol 2025-11-25); the Claude Code check used the current CLI.

- MCP specification: [lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) (`instructions` in `InitializeResult`), [tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools), [resources](https://modelcontextprotocol.io/specification/2025-11-25/server/resources) and the [current revision and extensions](https://modelcontextprotocol.io/specification)
- FastMCP [server](https://gofastmcp.com/servers/server) (`instructions` parameter)
- Claude Code [MCP](https://code.claude.com/docs/en/mcp) (tool search)

Which rule in your agent's prompt would give a wrong number if a second team's agent didn't know it?