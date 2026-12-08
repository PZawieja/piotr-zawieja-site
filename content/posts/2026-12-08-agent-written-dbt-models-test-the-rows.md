---
title: The agent rewrote your dbt model. Review the rows, not the SQL
date: 2026-12-08
published_at: '2026-12-08T09:05:54Z'
slug: agent-written-dbt-models-test-the-rows
description: Line-by-line review misses the bugs coding agents make. Pin each business
  rule as rows in a dbt unit test, and let humans own the expected output.
tags:
- dbt
- AI
read_time: 7
status: published
---

Reading every line a coding agent writes is the weakest check you have on its work. The diff is tidy, the names are better than yours, and the bug sits in a line that looks exactly like the lines around it.

"Always review AI-generated code" is good advice for a different problem. For a model that computes money, the question isn't whether the SQL reads well. It's whether the same inputs still produce the same rows.

<div class="post-brief">
<ul>
<li>A clean-looking refactor can still drop rows that no data test checks.</li>
<li>Reviewers approve plausible diffs, and agents write very plausible diffs.</li>
<li>Nine rows of expected output caught what a careful read missed.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">context</span>
<p>Kanalpay is a fictional Amsterdam payments company. The model, fixtures and dbt output below come from a dbt-duckdb project I built for this post. The refactor is my reconstruction of two mistakes that generated SQL makes easily.</p>
</div>

---

## The refactor that looked like an improvement

Kanalpay's `fct_payment_fees` charges merchants a percentage plus a fixed €0.25: 1.4% when the card and the merchant are in the same country, 2.9% otherwise. Enterprise merchants pay at most €25 per payment. Refunds give back the percentage, not the fixed fee.

Someone asked a coding agent to make the model "easier to extend with new rates". It moved the rates into a lookup table and folded three `CASE` branches into one expression. Thirty-four changed lines, all cleaner than before:

<img src="../assets/posts/agent-written-dbt-models-test-the-rows/pr-diff-approved.png" alt="Pull request view of fct_payment_fees.sql with 34 changed lines: a rates lookup CTE, an INNER JOIN on is_domestic, and one ROUND expression with LEAST for enterprise; a reviewer comment reads 'Much cleaner, LGTM' and CI shows not_null and unique passing.">

Two bugs went through that review:

- The €25 cap now applies *before* the fixed fee is added, so a large enterprise payment costs €25.25.
- Payments with no card country (some wallets don't send one) vanish. `NULL = 'NL'` is neither true nor false, so the `INNER JOIN` to the rates table matches nothing and the row is gone.

The `not_null` and `unique` tests on `payment_id` still pass. A missing row breaks neither of them.

You don't check a calculator by reading its circuit board. You type in sums you already know the answer to.

---

## Tests as data: the rows are the spec

A dbt [unit test](https://docs.getdbt.com/docs/build/unit-tests) does exactly that. You give the model a few made-up input rows in place of its real `ref()`, and list the rows it must return. dbt builds the model's SQL against your fake input, compares, and shows a diff when they differ. In `dbt build`, unit tests run *before* the model is materialized, so a broken refactor never reaches the table.

Kanalpay keeps both sides as CSV files that anyone in finance can open:

```text
tests/fixtures/fee_cases_input.csv
payment_id,merchant_tier,card_country,merchant_country,kind,amount_eur
1,standard,NL,NL,payment,100.00
2,standard,DE,NL,payment,100.00
3,standard,NL,NL,payment,0.50
4,enterprise,NL,NL,payment,5000.00
5,enterprise,FR,NL,payment,800.00
6,standard,NL,NL,refund,-40.00
7,enterprise,NL,NL,refund,-500.00
8,standard,US,NL,payment,19.99
9,standard,,NL,payment,10.00

tests/fixtures/fee_cases_expected.csv
payment_id,fee_eur
1,1.65
2,3.15
3,0.26
4,25.00
5,23.45
6,-0.56
7,-7.00
8,0.83
9,0.54
```

Each row is one rule: domestic, cross-border, a tiny payment, the cap, just under the cap, two refunds, rounding, and an unknown card country (which pays the cross-border rate). The input skips `merchant_id`: for CSV and dict fixtures you only list the columns the logic uses.

The YAML that ties them together:

```yaml
unit_tests:
  - name: fee_rules_by_case
    description: "One row per fee rule. Finance owns the expected file."
    model: fct_payment_fees
    given:
      - input: ref('stg_payments')
        format: csv
        fixture: fee_cases_input
    expect:
      format: csv
      fixture: fee_cases_expected
```

On the agent's refactor, `dbt test --select test_type:unit` printed this:

```text
actual differs from expected:

@@ ,payment_id,fee_eur
...,...       ,...
   ,3         ,0.26
→  ,4         ,25.00→25.25
   ,5         ,23.45
...,...       ,...
   ,8         ,0.83
---,9         ,Decimal('0.54')
```

Row 4 is the cap bug. The `---` on row 9 means an expected row is missing from the output. Both bugs, named, in under a second, and nobody had to spot them by reading.

<div class="pull-quote">
Let the agent own the SQL. Keep the expected rows for people who know what the money should be.
</div>

---

## Split the files by who may change them

The test only protects you if the agent can't "fix" it. An agent told to make the build green will happily edit `fee_cases_expected.csv` until it matches the buggy output. Then you have a passing test and a wrong fee.

<figure>
<picture>
<source media="(max-width: 600px)" srcset="../assets/posts/agent-written-dbt-models-test-the-rows/ownership-flow-mobile.svg">
<img src="../assets/posts/agent-written-dbt-models-test-the-rows/ownership-flow.svg" alt="Flow diagram: the agent edits models/fct_payment_fees.sql; dbt build feeds tests/fixtures/fee_cases_input.csv into the model and compares the result with fee_cases_expected.csv; both fixture files sit in a locked zone owned by finance analytics through CODEOWNERS; a mismatch fails CI before the model is materialized.">
</picture>
<figcaption>The agent works on the left. The fixtures on the right change only with a human owner's approval.</figcaption>
</figure>

Two lines make the split real. In `.github/CODEOWNERS`, with branch protection set to require code-owner review:

```text
/tests/fixtures/ @kanalpay/finance-analytics
```

And in the instructions file your agent reads (`CLAUDE.md`, `AGENTS.md` or similar): "Never edit files in tests/fixtures. If a unit test fails, stop and report the diff."

Writing the expected file has a side effect I didn't plan for. Finance's first question was what happens when a capped enterprise payment is refunded in full. The model returns €70 of fees on a payment that was charged €25. Nobody had written that rule down, and now it's a ticket and, once decided, row 10.

---

## Which rows to write

You don't need hundreds. You need one row per rule and one per edge:

- **Each branch** of every `CASE`, with numbers you can check by hand.
- **Each boundary**: just under, at and over a cap or threshold.
- **Nulls and unknowns** in every column that feeds a join or a condition.
- **Negatives**: refunds, reversals, corrections.
- **Rounding**: one amount that lands on a half cent.

<div class="decision-tree">
<p class="decision-tree-title">Which test catches it</p>
<div class="decision-step">
  <span class="decision-q">Logic gives a wrong number for a known input</span>
  <span class="decision-a"><strong>Unit test</strong> with a fixture row for that case</span>
</div>
<div class="decision-step">
  <span class="decision-q">Real data breaks an assumption (duplicates, new codes)</span>
  <span class="decision-a"><strong>Data test</strong> on the built table</span>
</div>
<div class="decision-step">
  <span class="decision-q">A plain column rename or a <code>min()</code></span>
  <span class="decision-a">Neither: the docs advise against unit-testing simple functions</span>
</div>
</div>

---

## Where this breaks

- **Fixtures only cover the cases you thought of.** The unknown-country row exists because someone remembered wallets. Keep data tests for the surprises real data brings.
- **Agents can draft input rows, not expected values.** If the agent writes both, it's grading its own homework. The expected column has to come from a person or a written spec.
- **The model's direct parents must exist in the warehouse.** Build them cheaply with `dbt run --empty` in CI.
- **Unit tests support SQL models only**, not materialized views, recursive SQL or introspective queries. Incremental logic needs `overrides: macros: is_incremental: true` in a second test.
- **Run them in development and CI, not production.** dbt Labs recommends excluding them there with `--exclude-resource-type unit_test`.

**Try this at work:** pick the model your team last let an agent touch, write five input rows and their expected output by hand, and run the test against the current SQL. If it fails, you've already learned something.

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>Reading the diff checks style, not behaviour</strong>: both Kanalpay bugs sat in lines that looked like improvements.</li>
<li><strong>Data tests miss dropped rows</strong>, because a missing row is still unique and not null.</li>
<li><strong>Pin each business rule as a fixture row</strong> in a dbt unit test, so a refactor has to reproduce the same output.</li>
<li><strong>Humans own the expected rows</strong>: protect <code>tests/fixtures/</code> with CODEOWNERS and tell the agent never to edit it.</li>
<li><strong>Write rows for branches, boundaries, nulls, negatives and rounding</strong>, not hundreds of typical cases.</li>
<li><strong>Writing expected output surfaces missing rules</strong>, which is worth doing even before an agent touches the model.</li>
</ul>
</div>

## Sources and version notes

Checked on 23 November 2026. Built with dbt-core 1.11.11 and dbt-duckdb 1.10.1; unit tests exist from dbt 1.8 and in dbt v2.

- [Unit tests](https://docs.getdbt.com/docs/build/unit-tests) (order in `dbt build`, `--empty`, limitations, running only in dev and CI) and the [unit test reference](https://docs.getdbt.com/reference/resource-properties/unit-tests)
- [Fixture formats](https://docs.getdbt.com/reference/resource-properties/data-formats) and [overrides](https://docs.getdbt.com/reference/resource-properties/unit-test-overrides)
- [Data tests](https://docs.getdbt.com/docs/build/data-tests)
- GitHub [about code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)

Which model in your project would you trust an agent to refactor if it had to reproduce nine rows exactly?