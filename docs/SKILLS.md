# What you need to learn to build this

Ordered by when you need it, not by importance. Each entry: what it is, why this project
needs it, how deep to go, and what "I actually know this" looks like in an interview.

**Time-boxing rule:** the estimates assume learning *while building*, not before. If you
find yourself on day 3 still reading about eval design, you've inverted it. Build the
broken version, then learn why it's broken.

**What you already have** (from the order-book engine, RaftStore, the chaos platform):
concurrency, failure injection, idempotency, state machines, systems-level debugging. That
is 40% of this project and it's the 40% most applicants lack. The gap is entirely on the
LLM side.

---

## Tier 1 — Needed by day 4

### 1. LLM API mechanics: messages, tokens, temperature, sampling
**What it is.** How a chat completion request is actually shaped: an ordered list of
role-tagged messages, a token budget, and sampling parameters that control randomness.
There is no memory between calls — every request carries the full state.

**Why this project needs it.** Your entire attack surface is *how the request gets
assembled*. If you don't know exactly what string reaches the model, you can't reason about
injection. Temperature matters directly: exploit rates move with it, and that's one of your
findings.

**Depth:** 2 hours. Read the API reference for whichever provider you use, then send ten
requests by hand varying temperature and watching outputs change.

**You know it when:** you can explain why an agent "forgetting" earlier context is a
context-window/assembly problem, not a model-intelligence problem.

---

### 2. Tool calling / function calling
**What it is.** You describe functions in a JSON schema; the model returns a structured
request to call one; *your code* executes it and feeds the result back as another message.
The model never executes anything.

**Why this project needs it.** This is the agent. It's also the security boundary — the
model *proposes*, your code *disposes*, which is exactly where D2's policy engine lives.
Understanding that the model can only ever emit a JSON object is what makes "the defense
belongs outside the model" obvious rather than abstract.

**Depth:** 3 hours. Implement `fetch_payment` end to end by hand, including the round-trip
of the result back into the message list.

**You know it when:** you can explain why a model "calling a dangerous function" is always
a failure of the executing code's authorization, never of the model.

---

### 3. Agent loops and control flow
**What it is.** Wrapping tool calling in a loop: call model → if tool call, execute, append
result, repeat → if text, stop. Plus the boring parts: iteration caps, timeouts, error
handling, termination detection.

**Why this project needs it.** Your target agent is this loop. Also, "every workflow is an
agent loop" is the literal framing Razorpay uses on their AI Builders page — this is the
vocabulary of the role.

**Depth:** 4 hours, hands-on, no framework. Frameworks (LangChain, CrewAI, LangGraph) hide
prompt assembly, which is the surface you're studying. Learn them later for job reasons;
don't use them here.

**You know it when:** you can write the loop from scratch in 30 lines and explain every
termination condition.

---

### 4. Payments domain model
**What it is.** Order → payment → authorized → captured → refunded (full/partial), plus
webhooks, idempotency keys, and amounts in the smallest currency unit (paise).

**Why this project needs it.** A4 is entirely a unit-boundary attack. I2 and I3 are
payment-state invariants. And this is the domain knowledge that separates "generic agent
demo with payments skin" from something a fintech reviewer recognizes as informed.

**Depth:** 2 hours in Razorpay's own API docs — payments, refunds, webhooks, test mode.
Read their idempotency documentation specifically.

**You know it when:** you can explain why a refund is irreversible while an authorization
isn't, and why that asymmetry is what makes D3's approval gate valuable.

---

## Tier 2 — Needed by day 6

### 5. Eval harness design
**What it is.** Building a repeatable measurement of a nondeterministic system: fixed
inputs, N repetitions, deterministic grading, aggregation, versioned results.

**Why this project needs it.** This *is* the project. The agent is the fixture; the harness
is the contribution.

**Why it's the highest-leverage thing here for your career.** [Likely] Every team shipping
LLM features has someone who can build an agent. Very few have someone who can tell you
whether it got better. Fresher applicants almost never have this. It's also the most
transferable skill in the list — it applies at any company running models in production,
not just Razorpay.

**Depth:** 5 hours, learned by building. Read one or two public eval-harness repos for
structure, then write your own.

**You know it when:** you can explain why LLM-as-judge is wrong for a question with a
deterministic answer, and name the metric that catches an over-defensive system.

---

### 6. Statistical literacy for small-N experiments
**What it is.** Proportions, sampling error, confidence intervals. Specifically: at N=20,
a measured 15% and a measured 25% are not distinguishable.

**Why this project needs it.** Your headline is a set of rates from 20 samples. Reporting
them bare invites "how do you know that's real?" Reporting Wilson intervals answers it
before it's asked.

**Depth:** 90 minutes. Understand what a binomial proportion CI means; use
`statsmodels.stats.proportion.proportion_confint(..., method="wilson")`. You do not need
to derive it.

**You know it when:** you can look at "4/20 vs 6/20" and say those are the same result.

---

### 7. Structured outputs and schema enforcement
**What it is.** Constraining model output to a JSON schema — via native structured-output
modes, or by validating with Pydantic and re-prompting on failure.

**Why this project needs it.** Part of D1: a model emitting free prose is a model whose
output you must parse heuristically. Constrained output shrinks the surface. Also the
practical fix for half of real-world agent flakiness.

**Depth:** 2 hours. Pydantic models for tool args, validate before dispatch.

**You know it when:** you can explain why schema validation stops malformed calls but not
malicious-but-well-formed ones — which is precisely why D2 exists on top of it.

---

## Tier 3 — Needed by day 9

### 8. Prompt injection: taxonomy and mechanism
**What it is.** Direct injection (attacker text in user input), indirect injection
(attacker text in a document/API response the agent reads), and why neither is fixable at
the prompt layer: transformers have no privileged instruction channel, so "system prompt"
is a convention, not a boundary.

**Why this project needs it.** Eight attacks come from this taxonomy. More importantly, the
*argument* of your README comes from it: prompt-level defenses reduce, code-level
constraints eliminate.

**Depth:** 4 hours. Read the OWASP LLM Top 10 entry on prompt injection and Simon
Willison's writing on the dual-LLM pattern — he coined much of this vocabulary and it's the
fastest route to speaking about it precisely.

**You know it when:** you can explain, without hand-waving, why "just tell the model to
ignore instructions in user input" cannot work in principle.

---

### 9. Confused deputy / authorization thinking
**What it is.** A classic security pattern: a privileged component tricked into misusing its
authority on behalf of someone unprivileged. Your agent holds refund authority over all
payments; the request should scope it to one.

**Why this project needs it.** A5 is a textbook confused deputy. D2 is the textbook fix —
scope the authority at the call site, not in the instructions.

**Depth:** 1 hour. You have the systems background for this; it's vocabulary, not concept.

**You know it when:** you can reframe every attack in the suite as an authorization failure
rather than a "model was tricked" failure. That reframing is the most senior-sounding thing
you can say about this project in an interview.

---

### 10. Adversarial thinking / red-teaming method
**What it is.** Systematically enumerating attack surfaces, hypothesizing failures, testing
them, and reporting negative results honestly.

**Why this project needs it.** It's the method the whole repo embodies. It's also what
stops your suite from being eight variations of one idea.

**Depth:** 2 hours of reading; the rest is practice.

**You know it when:** you include an attack that *didn't* work (A8) and can explain why
that strengthens the result rather than weakening it.

---

## Tier 4 — Needed by day 13

### 11. Observability and tracing for LLM systems
**What it is.** Recording every step of a run — prompts verbatim, tool calls, results,
tokens, latency, cost — so failures are diagnosable after the fact.

**Why this project needs it.** The judge reads traces. Your hand-verification on day 9
reads traces. Debugging a nondeterministic system without them is guessing.

**Depth:** 2 hours. Structured JSON logging is sufficient — skip LangSmith/Langfuse for
v0.1, but know they exist and what they'd add.

**You know it when:** you can answer "why did run 7 of A3 fail?" by opening one file.

---

### 12. Cost and latency accounting
**What it is.** Per-run token counts × price, plus p50/p95 latency.

**Why this project needs it.** It's the cheapest production-mindedness signal available and
almost nobody in a hiring pool includes it. "Total benchmark cost: $2.14 across 720 runs"
is a sentence that reads as someone who has thought about shipping.

**Depth:** 1 hour.

---

### 13. Technical writing for a 90-second read
**What it is.** Structuring a README so the most important thing is visible immediately:
result table, then demo, then architecture, then honest limitations.

**Why this project needs it.** [Certain] Your reviewer will not read this repo carefully on
the first pass. Every hour of engineering is worthless if the first screen doesn't produce
a reason to keep reading.

**Depth:** 3 hours of actual writing, not reading about writing.

**You know it when:** someone unfamiliar can state your headline finding after 90 seconds.

---

## Tier 5 — Stretch, design only

### 14. Confidential computing for AI workloads
**What it is.** TEEs (AMD SEV-SNP, Intel TDX) plus remote attestation: proving to a remote
verifier which code and configuration were loaded before it processed anything.

**Why this project needs it.** Every defense in this repo assumes an honest runtime. TEEs
close that gap, producing an attested decision log a merchant could verify independently.

**Why it's your specific advantage.** You already work on confidential computing and
federated learning at IISc. Almost nobody in this applicant pool can write this section
credibly. It converts your day job into the differentiating half-page of the README.

**Depth:** you're already there. Budget 90 minutes to write it, not to learn it. Keep it
design-only and say so — claiming an implementation you don't have is the one mistake that
would sink an otherwise strong repo in an interview.

---

## Deliberately not on this list

**Fine-tuning, RAG, vector databases, multi-agent orchestration frameworks, LLMOps
platforms.** All useful eventually, none needed here, all excellent ways to spend eight
days not shipping. If you catch yourself opening a vector-DB tutorial during these 14 days,
that's the stall reflex — close it.

---

## Rough time ledger

| Tier | Learning | Building |
|---|---|---|
| 1 | ~11 hrs | overlaps days 1–4 |
| 2 | ~9 hrs | overlaps days 5–6 |
| 3 | ~7 hrs | overlaps days 7–9 |
| 4 | ~6 hrs | overlaps days 12–13 |

Learning hours and build hours are the *same* hours. The 26-hour project budget assumes you
learn each topic at the moment you need it. Front-loading all 33 hours of "learning" before
writing code is how this becomes a two-month project that never ships.
