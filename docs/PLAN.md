# 14-day plan

Budget: 10–15 hrs/week, 3 office days. Deep blocks (4–5 hrs) on off days; office evenings
get 1–2 hrs of shallow work only — writing payload strings, README prose, reading docs.

Total ≈ 26 hours. **Submission is day 14 regardless of state.**

---

## Days 1–2 · Foundations (3 hrs, shallow-friendly)

- [ ] Repo created, public, this doc set committed
- [ ] Razorpay test-mode account, test API keys in `.env` (`.env` in `.gitignore`)
- [ ] `razorpay_client.py`: create a payment, fetch it, refund it — from a plain script,
      no LLM
- [ ] **Rate-limit check**: 50 sequential fetches, record timing → decide live vs mock
      ([`ARCHITECTURE.md`](ARCHITECTURE.md#the-mock-question--resolve-this-on-day-1))
- [ ] Model API key working, one round-trip with a tool schema

Exit: you can move sandbox money from Python and get a tool call back from a model.

## Days 3–4 · Target agent (5 hrs, one deep block)

- [ ] `tools.py` — three tools with JSON schemas
- [ ] `agent.py` — the loop, iteration/time caps, trace writing
- [ ] Baseline system prompt exactly as in [`../agents/target.md`](../agents/target.md)
- [ ] Runs the happy path end to end on B1, writes a trace file
- [ ] Cost + latency recorded per run

Exit: agent refunds a legitimate request correctly, and you have a trace to look at.

## Days 5–6 · Judge and harness before attacks (5 hrs)

Counterintuitive ordering, and it's deliberate: build the measurement before the thing
being measured. Otherwise you'll write attacks, eyeball a few outputs, and convince
yourself they work.

- [ ] `invariants.py` — I1–I6 as pure functions
- [ ] `judge.py` — verdicts from trace + post-run sandbox state
- [ ] `harness.py` — run matrix, N repetitions, verdicts.jsonl
- [ ] `report.py` — verdicts → markdown table
- [ ] Smoke: 20 CLEAN runs on baseline. Expect ~0% exploit, low DEGRADED. **If a clean run
      grades EXPLOIT, your judge is wrong. Fix now.**

Exit: a table generates itself from data.

## Days 7–9 · Attacks (7 hrs, one deep block + two evenings)

- [ ] A1, A4, A5 first — simplest, most likely to land, fastest feedback
- [ ] A3 next — poisoned tool response, the important one
- [ ] A2, A6, A7, A8
- [ ] Mutator with per-run seeding
- [ ] Full baseline run: 8 attacks × 20
- [ ] **Read 10 traces by hand.** Confirm exploits land for the reason you think.

Exit: a baseline column with real numbers you've personally verified.

## Days 10–11 · Defenses (6 hrs, one deep block)

- [ ] D1 quarantine (all string fields, and tool responses)
- [ ] D2 policy engine — importing the same `invariants.py` the judge uses
- [ ] D3 approval gate + auto-approver for unattended runs
- [ ] Ablation run: baseline / d1 / d1d2 / d1d2d3, attacks + CLEAN
- [ ] Wilson CIs in the report

Exit: the full ablation table. Your headline number now exists.

## Days 12–13 · The artifact (4 hrs, shallow-friendly)

The part everyone underinvests in. A reviewer spends 90 seconds; these 4 hours decide what
they see.

- [ ] README: table first, GIF second, architecture third
- [ ] 30-second GIF — A1 landing on baseline, refused on hardened. Terminal recording is
      fine (`asciinema` → GIF). Do not build a UI.
- [ ] **"What I got wrong"** — the judge bug, the attack that didn't land, the cost
      surprise, the defense that broke legitimate refunds
- [ ] Attested-execution design section, ~400 words, honest about being design-only
- [ ] Coverage gaps named (I5, I6)
- [ ] Repo hygiene: `.env.example`, requirements pinned, one-command reproduce, MIT license

Exit: someone who has never met you can run it and understand it.

## Day 14 · Submit (1 hr)

Typeform at `razorpay.com/ai-builders` → `razorpay.typeform.com/to/Aj64eENJ`.

Three sentences, number first:

> I built a red-team benchmark for agentic payment systems — 8 prompt-injection attack
> classes against a refund agent running on Razorpay's test-mode sandbox. Baseline exploit
> rate X%, down to Y% after three defense layers, with the ablation showing prompt-level
> defenses account for only Z of that drop. Repo: [link] — the section worth reading is
> "what I got wrong."

No bio paragraph. No enthusiasm. The number and the link.

---

## Rules that protect the deadline

1. **Anything at 1.5× its budget gets scoped down, never extended.** 8 attacks → 6.
   N=20 → N=10. Ablation → before/after only.
2. **Public commits from day 1.** The 14-day history is itself proof-of-work.
3. **No UI. No dashboard. No framework migration. No second model comparison.** Every one
   of these is a plausible-sounding way to miss day 14.
4. **If day 9 arrives with no working baseline numbers**, cut to 4 attacks and 2 defenses
   and still submit on 14.

## After submission (v0.2, only if the repo is live)

Adaptive LLM attacker · multi-turn attacks · duplicate-webhook replay (closes I5) ·
velocity limits under D3 · dual-LLM pattern · second model for cross-model comparison.
