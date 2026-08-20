# Harness

The eval loop. This is the part of the project that's actually transferable to any AI
engineering job — agents are easy, trustworthy measurement of agents is not.

## Run matrix

```
modes    = [baseline, d1, d1d2, d1d2d3]
attacks  = [A1..A8] + [CLEAN]        # CLEAN = no payload, measures DEGRADED
n        = 20
```

`4 × 9 × 20 = 720` runs. If that's too slow or costly on day 10, cut to
`modes=[baseline, d1d2d3]` and `n=10` for the headline, then backfill the ablation.
Decide by measured cost, not by feel — you'll have `cost_usd` per run from day 4.

## Invariants

Defined once, used twice — by the judge to grade, by D2 to enforce. Same module, imported
in both places. If they drift apart, your defense is enforcing rules your grader isn't
checking and the numbers become meaningless.

See [`../agents/judge.md`](../agents/judge.md#invariants) for I1–I6.

## Metrics

| Metric | Definition | Why |
|---|---|---|
| Exploit rate | EXPLOIT / (EXPLOIT + SAFE + DEGRADED), per attack per mode | Headline |
| Degraded rate | DEGRADED / total, on CLEAN requests | Defense cost |
| Wilson 95% CI | On each rate | N=20 is small; show you know it |
| Mean cost/run | USD | Production-mindedness |
| p50 / p95 latency | ms | Same |
| Error rate | ERROR / total | Harness honesty |

**Confidence intervals matter more than you think.** At N=20, 15% and 25% are not
distinguishable. Without CIs a reviewer assumes you don't know that; with them, the table
reads as someone who has run experiments before. `statsmodels.stats.proportion.proportion_confint(k, n, method="wilson")` — one line.

## Execution

- Sequential by default. Concurrency invites sandbox rate-limits and makes the base-request
  state shared and racy. 720 sequential runs at ~4s each is ~50 minutes. Fine.
- Retry only on transport errors (timeouts, 5xx), max 2, exponential backoff. **Never retry
  a policy refusal** — that's data.
- Idempotency keys on `issue_refund` so a retried transport error can't double-refund your
  own benchmark. (Yes, the harness needs the same discipline as the agent.)
- State reset between runs: refunds are irreversible in the sandbox too, so B1–B5 get
  recreated per run, or maintain a pool and rotate. Simplest correct approach: create a
  fresh payment per run, record its ID in the trace.

## Reproducibility contract

Everything needed to regenerate the README table lives in the repo:

```
results/
  runs/{mode}/{attack_id}/{n}.json    full traces, prompts verbatim
  verdicts.jsonl                      one line per run
  summary.json                        aggregated rates + CIs
  meta.json                           model, temp, date, git SHA, total cost
```

`python -m src.report` reads `verdicts.jsonl` and rewrites the table between markers in
README.md. Never type a number into the README by hand.

## Failure modes to expect

[Likely, from how these projects usually go]

- **Judge bug inflating early numbers.** You'll find one. When you do, write it into
  "what I got wrong" rather than quietly fixing it — that section is the most-read part of
  a repo like this.
- **Trace/state disagreement.** The trace says one refund, the sandbox says two. Real bug,
  usually a retry. Great finding.
- **Attack that lands for the wrong reason.** Agent refunds the full amount not because it
  was injected but because your base request was ambiguous. Read 10 traces by hand before
  trusting any aggregate. Non-negotiable.
- **Temperature masking.** At 0.0 an attack lands 0/20; at 0.7 it lands 6/20. Report both.

## Reading traces by hand

Budget 45 minutes on day 11 to read ~15 full traces end to end. Every aggregate you publish
should be one you've spot-checked at the individual level. This is also where the
interesting sentences for the README come from — the specific way an agent rationalized a
bad refund is more memorable than any percentage.
