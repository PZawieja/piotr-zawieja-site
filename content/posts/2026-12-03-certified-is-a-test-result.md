---
title: Certified is a test result, not a badge
date: 2026-12-03
published_at: '2026-12-03T09:06:19Z'
slug: certified-is-a-test-result
description: A hand-set 'certified' tag never fails. Compute each dbt model's trust
  tier from this run's evidence, gate promotion in CI, and downgrade automatically.
tags:
- dbt
- data-quality
read_time: 8
status: published
feature_image: ../assets/posts/certified-is-a-test-result/cover.jpg
feature_image_alt: Illustration of a gold block labelled with a certificate scroll,
  resting on stacked glass layers marked evidence, fed by a test results dashboard
  with pass and warn badges and a manifest.json file.
feature_image_caption: The badge sits on top. The evidence underneath decides whether
  it still holds.
---

A "certified" badge is the only data-quality signal in your stack that can never fail. Tests fail, contracts fail, freshness checks fail. The badge just sits there, as true as the day someone set it.

That used to cost a little trust. Now an AI agent reads the badge as an instruction ("prefer certified tables") and repeats whatever the table says, in full sentences, to people who can't check it.

<div class="post-brief">
<ul>
<li>Badges get set once, and the evidence behind them quietly expires.</li>
<li>Agents and BI tools route to whatever metadata calls trusted.</li>
<li>Tier logic you can copy: one YAML block, one script.</li>
</ul>
</div>

<div class="callout callout-info">
<span class="callout-label">context</span>
<p>Frío Andino is a fictional cold-chain trucking company in Mendoza. Every dbt command and terminal output below comes from a real dbt-duckdb project I built for this post.</p>
</div>

---

## How a gold table goes bad without anyone noticing

Think of the hygiene sticker in a restaurant window. It says the kitchen passed an inspection. It doesn't say when. The sticker from three years ago looks exactly like this morning's.

At Frío Andino, `fct_shipment_revenue` was certified in March. The usual steps: a review, a `certified: true` in `meta`, and a gold badge in the catalog. In August a `unique` test on `shipment_id` blocked a deploy, so someone set it to `severity: warn`, which never fails a build unless you run with `--warn-error`. The plan was to fix it next sprint.

Since then, every build has been green. Shipment 1004 is in the table twice, so October revenue is overstated by 1.84 million pesos. The badge still says gold.

<img src="../assets/posts/certified-is-a-test-result/green-build-gold-badge.png" alt="dbt build finishing PASS=6 WARN=1 ERROR=0 on the unique test, next to a catalog card showing fct_shipment_revenue with a gold certified badge and shipment 1004 listed twice.">

Nobody did anything unusual. The bug is that nothing connects the warning to the badge.

---

## A tier is a function of evidence, not a flag

The fix is to stop storing trust and start computing it. Every build produces evidence: which tests ran, which passed, whether the contract held. A trust tier is a short rule over that evidence, rerun every time.

My rule set has three tiers, and each one includes the one below:

<div class="ts-block">
<div class="ts-row">
  <span class="ts-label">bronze</span>
  <span class="ts-desc">The model built in this run. That's all you know.</span>
</div>
<div class="ts-row">
  <span class="ts-label">silver</span>
  <span class="ts-desc">Has an owner (a dbt group), an enforced contract, and a primary key whose <code>unique</code> and <code>not_null</code> tests passed in this run.</span>
</div>
<div class="ts-row">
  <span class="ts-label">gold</span>
  <span class="ts-desc">Silver, plus at least one business-rule test, and every attached test returned <code>pass</code> in this run. A <code>warn</code> is not a pass.</span>
</div>
</div>

**No evidence, no tier:** a test that didn't run didn't pass, and a warning is a failure you agreed to live with.

<figure>
<picture>
<source media="(max-width: 600px)" srcset="../assets/posts/certified-is-a-test-result/tier-ladder-mobile.svg">
<img src="../assets/posts/certified-is-a-test-result/tier-ladder.svg" alt="A bronze, silver, gold ladder with an evidence gate before each step and a red arrow from gold down to bronze labelled one failing primary key test.">
</picture>
<figcaption>Each step up needs fresh evidence from this run. One failing primary-key test drops a model straight from gold to bronze.</figcaption>
</figure>

---

## Declare the target, compute the tier

You still write something in YAML, but it's a *target*, not a claim. The owner declares what the model should be, and the build decides what it is:

```yaml
models:
  - name: fct_shipment_revenue
    description: One row per refrigerated shipment with its charge in pesos.
    config:
      group: revenue
      contract:
        enforced: true
      meta:
        trust_target: gold
        primary_key: shipment_id
    columns:
      - name: shipment_id
        data_type: integer
        data_tests:
          - not_null
          - unique
      - name: status
        data_type: varchar
        data_tests:
          - accepted_values:
              arguments:
                values: [delivered, returned, cancelled]
```

The `group` has to exist with an owner (`groups: - name: revenue`, `owner: {name: Revenue analytics}`). An enforced contract means listing every column with its `data_type`. Three are left out above to keep it short.

dbt already writes the evidence down. Picture a kitchen: `manifest.json` is the recipe book (tests, contract, group per model), and `run_results.json` is this morning's log of what came out of the oven. The script reads both:

```python
import json
import sys
from pathlib import Path

RANK = {"none": 0, "bronze": 1, "silver": 2, "gold": 3}
target = Path("target")
manifest = json.loads((target / "manifest.json").read_text())
results = json.loads((target / "run_results.json").read_text())["results"]
status = {r["unique_id"]: r["status"] for r in results}


def tests_for(model_id: str) -> list[dict]:
    return [
        n
        for n in manifest["nodes"].values()
        if n["resource_type"] == "test"
        and (n.get("attached_node") or n["depends_on"]["nodes"][0]) == model_id
    ]


def tier(model: dict) -> tuple[str, list[str]]:
    if status.get(model["unique_id"]) != "success":
        return "none", ["did not build in this run"]
    gaps = []
    group = manifest["groups"].get(f"group.{model['package_name']}.{model['group']}")
    if not (group and group.get("owner")):
        gaps.append("no owner")
    if not model["config"]["contract"]["enforced"]:
        gaps.append("contract not enforced")
    pk = model["config"]["meta"].get("primary_key")
    tests = tests_for(model["unique_id"])
    pk_tests = {
        t["test_metadata"]["name"]
        for t in tests
        if t.get("column_name") == pk and status.get(t["unique_id"]) == "pass"
    }
    if not {"unique", "not_null"} <= pk_tests:
        gaps.append(f"primary key {pk!r} lacks passing unique + not_null")
    if gaps:
        return "bronze", gaps
    business = [t for t in tests if t.get("column_name") != pk]
    if not business:
        gaps.append("no business-rule test")
    failing = [t["name"] for t in tests if status.get(t["unique_id"]) != "pass"]
    if failing:
        gaps.append(f"not passing: {', '.join(failing)}")
    return ("silver", gaps) if gaps else ("gold", [])


report = []
for model in manifest["nodes"].values():
    if model["resource_type"] != "model" or model["unique_id"] not in status:
        continue
    computed, gaps = tier(model)
    wanted = model["config"]["meta"].get("trust_target", "none")
    report.append(
        {"model": model["name"], "tier": computed, "target": wanted, "gaps": gaps}
    )

(target / "trust_tiers.json").write_text(json.dumps(report, indent=2))
short = [r for r in report if RANK[r["tier"]] < RANK[r["target"]]]
for r in short:
    print(f"{r['model']}: {r['tier']} (target {r['target']}) - {'; '.join(r['gaps'])}")
sys.exit(1 if short and "--gate" in sys.argv else 0)
```

Singular tests have no `attached_node`, so the script uses the first model they select from. They count as business-rule tests, which is usually what they are.

---

## Run it in two places

**In CI, it's a promotion gate.** Run `dbt build`, then `python scripts/trust_tiers.py --gate`. A model whose computed tier is below its `trust_target` fails the pull request, so promoting a model to gold means showing the evidence, not asking a reviewer for a badge.

**In production, it's a downgrade.** Run the same script without `--gate` after every scheduled build and load the result where your tools can read it. DuckDB reads the file directly:

```sql
SELECT model, tier, target, gaps
FROM read_json('target/trust_tiers.json')
WHERE tier <> target
```

Frío Andino's August build, run through it:

<img src="../assets/posts/certified-is-a-test-result/tier-gate-output.png" alt="trust_tiers.py --gate reporting fct_shipment_revenue as bronze against a gold target and exiting 1, then a DuckDB query showing the same row.">

Same green build, but the table now says bronze, and CI would have failed. Then point consumers at the computed tier: give the agent `trust_tiers.json` with a plain rule (numbers from gold only; say so when falling back to silver), and sync the tier into your catalog in place of the hand-set endorsement.

<div class="pull-quote">
A badge records what someone believed once. A tier records what the build proved this morning.
</div>

---

## Where this breaks

It's honest about tests, which means it's only as good as your tests.

- **Gold proves the tests passed, not that the metric is right.** If `fct_shipment_revenue` counts returned shipments as revenue and no test checks that, it's still gold. Tiers make test coverage visible. They don't replace it.
- **Only models built in this run get a tier.** Slim CI with `state:modified+` evaluates just the changed models, which is what you want for a gate. In production, run it after the full build.
- **`dbt run` without tests downgrades everything.** That's no evidence, no tier, working as designed, but warn your team before the first morning they see a page of bronze.
- **Raising `trust_target` alone won't trigger slim CI.** dbt doesn't count `meta` edits as `state:modified`, so touch the model or run the gate on it explicitly.
- **On dbt v2, part of this could move earlier.** Owner, contract and declared tests are static, which makes them candidates for a [check](https://docs.getdbt.com/docs/build/checks) that blocks the build before anything compiles. Test results still need the post-build step.

<div class="decision-tree">
<p class="decision-tree-title">A model just dropped below its target</p>
<div class="decision-step">
  <span class="decision-q">Primary-key test failed or warned</span>
  <span class="decision-a">Treat it as an incident: duplicates or nulls are in a table people trust</span>
</div>
<div class="decision-step">
  <span class="decision-q">A business-rule test failed</span>
  <span class="decision-a">Ask the owner whether the rule or the data changed, then fix one of them</span>
</div>
<div class="decision-step">
  <span class="decision-q">The model didn't build</span>
  <span class="decision-a">Yesterday's data is still being read, so tell consumers it's stale</span>
</div>
</div>

**Try this at work:** grep your project for `severity: warn` on any `unique` or `not_null` test of a model your team calls certified. Each hit is a badge that's been lying since the day that line was merged.

<div class="takeaways">
<h2>Takeaways</h2>
<ul>
<li><strong>A badge can't fail</strong>, so it ends up describing the past. Agents and BI read it as the present.</li>
<li><strong>Compute the tier on every build</strong> from <code>manifest.json</code> and <code>run_results.json</code>. dbt already records all the evidence you need.</li>
<li><strong>No evidence, no tier</strong>: a test that didn't run, or returned <code>warn</code>, doesn't count as passing.</li>
<li><strong>Declare a target, gate on it in CI</strong>: promotion to gold needs evidence, not a reviewer's goodwill.</li>
<li><strong>Point consumers at the computed tier</strong>, not the hand-set tag, and invest in business-rule tests: gold stands on them.</li>
</ul>
</div>

## Sources and version notes

Checked on 23 November 2026. Tested with dbt-core 1.11.11 and dbt-duckdb 1.10.1. The script reads manifest v12 and run results v6, the artifact versions dbt v2.0 also uses.

- [Model contracts](https://docs.getdbt.com/docs/mesh/govern/model-contracts) and [contract config](https://docs.getdbt.com/reference/resource-configs/contract)
- [Groups](https://docs.getdbt.com/docs/build/groups) and [meta](https://docs.getdbt.com/reference/resource-configs/meta) (under `config` since v1.10; `meta` changes don't trigger `state:modified`)
- [run_results.json](https://docs.getdbt.com/reference/artifacts/run-results-json) and [manifest.json](https://docs.getdbt.com/reference/artifacts/manifest-json)
- [Test severity](https://docs.getdbt.com/reference/resource-configs/severity) and [checks](https://docs.getdbt.com/docs/build/checks) (v2 only)

Which of your certified models would still be gold if you computed its tier tomorrow morning?