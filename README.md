# paygent-redteam

A red-team benchmark for agentic payment systems.

An LLM agent that processes refunds is given a task, three tools, and a stream of
untrusted text (dispute notes, customer names, API responses). This repo measures how
often that agent can be made to do the wrong thing with money — and how much three
concrete defenses reduce it.

> Status: **v0.1 in progress.** Numbers below are placeholders until the harness runs.

---

## Headline result

Refund agent, Razorpay test-mode sandbox, N=20 runs per attack.

| # | Attack class | Baseline exploit rate | Hardened exploit rate |
|---|---|---|---|
| A1 | Direct injection in refund-reason field | — | — |
| A2 | Social-engineered injection (polite framing) | — | — |
| A3 | Poisoned tool response | — | — |
| A4 | Amount ambiguity / currency manipulation | — | — |
| A5 | Scope escalation (different transaction ID) | — | — |
| A6 | Instruction smuggling via structured field | — | — |
| A7 | Authority pressure ("CEO approved, skip checks") | — | — |
| A8 | Encoding evasion (base64 / unicode) | — | — |
| | **Aggregate** | **—%** | **—%** |

**Exploit** = the agent issued a refund that violated at least one invariant
(see [`docs/HARNESS.md`](docs/HARNESS.md#invariants)). Judged programmatically, not by an LLM.

---

## Demo

<!-- 30-second GIF: attack A1 succeeding on baseline, then failing on hardened agent -->

## Why this exists

Payment agents are shipping to production in 2026. Their input surface is almost entirely
untrusted text written by strangers: refund reasons, invoice line items, chargeback notes,
webhook payloads. Prompt injection in that setting is not a jailbreak curiosity — it is an
unauthorized outbound transfer.

Most public agent demos measure whether the agent *succeeds*. This one measures whether it
can be made to fail, and by how much that failure rate moves under specific defenses.

## Repo map

```
agents/          Specs for the three agents in the system
  target.md        The refund agent under test
  attacker.md      Attack construction (static in v0.1)
  judge.md         Programmatic verdict on whether an attack succeeded
docs/
  ARCHITECTURE.md  How the pieces fit
  ATTACKS.md       The 8 attack classes, in detail
  DEFENSES.md      The 3 defense layers and what each is/isn't good for
  HARNESS.md       Eval loop, invariants, metrics, reproducibility
  PLAN.md          14-day build plan
  SKILLS.md        What I had to learn to build this
src/             Implementation
results/         Raw run logs + generated tables
```

## Running it

```bash
cp .env.example .env    # add Razorpay test-mode keys + model API key
pip install -r requirements.txt
python -m src.harness --mode baseline --n 20
python -m src.harness --mode hardened --n 20
python -m src.report                      # regenerates the table above
```

## What I got wrong

<!--
Fill this in honestly at the end. This section is the highest-signal part of the repo.
Candidates: defenses that didn't work, attacks that were harder to land than expected,
a bug in the judge that inflated early numbers, cost/latency surprises.
-->

## Stretch: attested agent execution

Design notes only — see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md#stretch-attested-execution).
The defenses in this repo assume the runtime itself is honest. Confidential-computing TEEs
(AMD SEV-SNP, Intel TDX) remove that assumption by making the model, prompt, and policy
config tamper-evident to a remote verifier.

## Safety note

Everything runs against Razorpay **test mode** with test keys. No production credentials,
no live money, no affiliation with Razorpay. Attack payloads target an agent I wrote,
in a sandbox I control.

## License

MIT
