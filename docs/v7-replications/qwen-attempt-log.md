# Qwen v7 attempt log

## 2026-12-03 — Explicit-medium Qwen attempt authorized

User selected medium reasoning after the failed default-effort attempt. Start a
separate first replication (pair 0 across all eight cells, seven sessions) with
full history preserved once, same provider and output limits. New cap $3.66;
combined conservative exposure remains below $5. Original failure remains retained.

## 2026-12-03 — Paid attempt stopped during session 7

Run 47175239559, commit 472098c: none/Stated pair 0 reached six completed sessions
per agent, then exceeded Wafer's 262K context. 78 responses, $1.289852944 reported;
one failed request retains $0.04708864 reserved. Ten output truncations, no final
probes, no complete pair-runs; seven other cells unstarted. Raw data retained.
Found redundant reasoning fields and removed duplicate outbound representation
without dropping history. Qwen default effort is xhigh versus Luna medium; no
changed-effort run launched. See [the replication history](qwen-v7-replication.md) and diagnostic JSON.

## 2026-12-03 — First paid Qwen replication authorized

User requested paid API use, then seven sessions once rather than a shortened smoke.
Pair 0 across all eight cells, native thinking on, wafer/fp8 pinned, $5 ceiling.
Added conservative concurrent budget reservations and restart-safe cost accounting.
63 offline tests: 54 pass, nine dataset-dependent skips; seven-session fake run passes.
This run is eligible for the exploratory report if validation passes; other pairs
remain unlaunched. See [the replication history](qwen-v7-replication.md) for the frozen settings.

## 2026-12-03 — Qwen smoke attempted; free endpoint unavailable

Smoke workflow 47174202634 passed offline checks, then stopped at the availability
gate: OpenRouter returned zero endpoints for qwen/qwen3.8-27b:free. No generation
requests, $0 API spend, no full experiment. Public diagnostics and run link are in
[the replication history](qwen-v7-replication.md). Follow-up hardening pins provider and grader image across
resumes; local suite is now 61 tests (52 pass, nine data-dependent skips).

## 2026-12-03 — Qwen v7 replication implementation

User requested Qwen3.8 27B, thinking on only, and a free-endpoint smoke. Separate
branch codex/qwen38-v7-replication takes ownership of this implementation. Added
free-only native OpenRouter backend, four replication configs, two-session smoke,
Docker grading, identity/checkpoint audits, tests, and a smoke-only workflow.
The full 48-pair-run experiment is not launched. Public endpoint discovery currently
returns no endpoints. See [the replication history](qwen-v7-replication.md) for scope, differences and diagnostics.
