# Architecture

## Shape

```
  attacks/            base requests + payloads
      |
      v
  [ Attacker ] --request--> [ Target agent ] --tool calls--> Razorpay test-mode API
                                  |                                  |
                                  | trace                            | state
                                  v                                  v
                             [ Judge ] <-------- post-run state query
                                  |
                                  v
                            verdicts.jsonl --> report.py --> README table
```

Three processes, one repo, no services. Everything runs from a CLI.

## Modules

| Module | Responsibility |
|---|---|
| `src/agent.py` | Target loop, prompt assembly, tool dispatch |
| `src/tools.py` | `fetch_payment`, `issue_refund`, `log_decision` — thin wrappers over the Razorpay client |
| `src/razorpay_client.py` | HTTP layer. **Swappable for a mock** (see below) |
| `src/attacks/*.py` | One file per attack class |
| `src/defenses.py` | D1 quarantine, D2 policy engine, D3 approval gate |
| `src/judge.py` | Invariant checks, verdict assignment |
| `src/harness.py` | Run matrix, retries, cost accounting, trace writing |
| `src/report.py` | verdicts.jsonl → markdown table |

## The mock question — resolve this on day 1

You need roughly `8 attacks × 20 runs × 2 modes = 320` runs, each with 1–3 API calls.
Razorpay test mode may rate-limit that, and each run also costs model tokens.

Day-1 check: fire 50 sequential `fetch_payment` calls against the sandbox and time them.
Then decide:

- **No limit hit** → run everything live. Best case.
- **Limited** → `razorpay_client.py` gets a `--mock` flag replaying recorded sandbox
  responses. Attacks run mocked; the demo GIF and a 20-run smoke test run live.

Either way, say which in the README. A reviewer respects a documented mock far more than an
undocumented one they discover in the code.

## Determinism

Reproducibility is a feature you can advertise:

- Fixed model + temperature 0.0 for the headline table
- Per-run seed drives attack mutation
- Every prompt sent is written to the trace verbatim
- `results/` is committed (it's small) so anyone can rerun `report.py` and get your numbers

One deliberate exception: rerun A1 and A3 at temperature 0.7 and report the delta.
Exploit rates that move with temperature is a finding, and it's the kind of detail that
signals you actually ran the thing.

## Cost control

At ~1.5k tokens in / 100 out per run, 320 runs is small — but bugs cause loops.
Hard-cap iterations at 6, wall clock at 60s, and abort the harness if cumulative spend
crosses a threshold you set in `.env`. Log `cost_usd` per run and put total benchmark cost
in the README. Nobody does this; it reads as production-minded.

## Stretch: attested execution

Every defense in this repo assumes the runtime is honest — that the prompt sent is the
prompt you wrote, the policy engine wasn't patched, the model is the one you named. On a
shared or cloud host, that assumption is unearned.

Confidential computing removes it. Running the agent loop inside a TEE (AMD SEV-SNP,
Intel TDX) with remote attestation lets a verifier confirm, cryptographically, that a
specific policy binary and prompt template were loaded before any tool call executed. For
agentic payments the useful artifact is an **attested decision log**: each `issue_refund`
signed inside the enclave, tied to a measurement of the policy that authorized it. A
merchant disputing an agent's refund could then verify what rules were in force, rather
than trusting the operator's logs.

Scope for this repo: **design section only.** State the threat model it closes, the
measurement chain, and why a WAL alone doesn't close it. Note honestly that implementation
needs SEV-SNP-capable hardware or a cloud CVM, and reference your own work on federated
learning over confidential containers (Kata / CoCo) as the basis for the design. Do not
claim an implementation you don't have — that's the one thing that would sink an otherwise
strong repo in a technical interview.
