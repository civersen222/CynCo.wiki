# Outcome Ledger

The labeled per-mission dataset at `benchmark/cynco-ledger/missions.NNNN.jsonl` — committed to git because **the dataset is the deliverable**. Full schema with field-by-field commentary: [benchmark/cynco-ledger/README.md](https://github.com/civersen222/CynCo/blob/main/benchmark/cynco-ledger/README.md). This page is the short version.

## What one row carries

- **Identity & dispatch:** `missionId`, `briefFile`, `marker`, `cwd`, `dispatchedAt`, `durationS`
- **Structural verdicts:** `outcome` (landed / timeout / zero_tool_fail), `verified` (the check-cmd's exit code — `null` = unmeasured), `verify` (what produced it), `exitReason`, `markerSeen`
- **Behavioural label:** `mutationSweep` — patched separately, scoped to mutations that survived on the pre-wave tree
- **Sweepability:** `commitRange` (`{base, head}`) — exactly the commits this mission made; `base === head` is the measured answer "committed nothing"
- **Telemetry:** `turns` (per-turn governance), `s5Decisions`, `controlSignals`, `toolTransport`, `toolStats` (incl. `byClass` and `maxCallsWithoutSourceEdit`/`maxCallsWithoutCommit`), `tokenStats` (real server timings — `null` when unmeasured, never zeros)
- **Stage-1 probe:** `probe` — what the in-loop probe saw and did (`runs`, `fails`, `overrides`, …); `null` when dispatched without a probe-cmd
- **Integrity:** `history` (reflog check: is the surviving history all of it?), `graderProbes`, `regulatorFidelity`, `taskIds` (join key to reward files)
- **Hand-patched, some rows only:** `spotAudit` (every-5th-record audit), `verifyCorrection`

## The labeling rule

- **success** = `outcome === "landed" && verified === true` and the mutation sweep has no survivor a DoD item claimed to own
- **failure** = anything else
- **unlabeled** = `verified === null` or `mutationSweep === null` — **an unmeasured mission is not a passing one. Exclude it; do not default it.**

## Two lessons baked into the schema

1. **`verified` is narrower than the brief.** It is one command's exit code. Record #60 was `landed + verified: true` with a green suite while three of sixteen gated DoD items were not done. Consequence: dispatch each wave with its own DoD gate as the check-cmd, and patch `mutationSweep` separately as the behavioural label.
2. **Absence is not cleanliness.** `null` fields mean *unmeasured* everywhere: token stats, sweeps, history. A field that can't distinguish "nobody counted" from "counted zero" will eventually be read as the wrong one.
