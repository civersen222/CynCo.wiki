# Mission Harness

How CynCo runs unattended: one long-horizon brief, no user round-trips, a marker commit as the finish line. Authoritative sources: the usage headers of `scripts/dispatch-mission.sh` and `scripts/cynco-mission-driver.mjs`.

## Dispatch

```bash
scripts/dispatch-mission.sh <brief-file> <marker> [cwd] [timeout-s] [check-cmd] [probe-cmd]
```

This boots a **fresh engine** (never reuse a stale one) and hands the run to the driver:

```bash
bun scripts/cynco-mission-driver.mjs <task-file> <commit-marker> [cwd] [timeout-s] [check-cmd] [probe-cmd]
```

The driver watches for the marker substring in `git log`, polls HEAD every 30 s for commit counting, and closes the run on marker, timeout, engine exit, or a silent engine. On close it:

1. runs the **check-cmd** and records its exit code as `verified` (one command's exit code — nothing more),
2. reads HEAD one final time so `commitRange` is exactly the commits this mission made,
3. snapshots uncommitted work,
4. appends one labeled row to the [Outcome Ledger](Outcome-Ledger).

## In-loop probe (Stage 1, S3*)

Pass a `probe-cmd` and the driver runs it **inside the loop**: at quiescent turn boundaries after a landed commit. A FAIL's verbatim output tail is injected back into the conversation as a user message, so the agent hears about a regression while it can still fix it.

- `CYNCO_PROBE_TIMEOUT_MS` — required with a probe-cmd, **fail-closed** (dispatch default 600000)
- `CYNCO_MAX_PROBE_OVERRIDES` — how many FAIL-injections may override an exit decision (default 3)
- The probe must be **cheap** — a suite count, not the sealed gate chain
- Everything the probe saw and did lands in the ledger row's `probe` block

Decision logic lives in the tested module `scripts/cynco-probe.mjs`; the driver itself is untested by policy — decisions live in tested modules.

## Env vars that matter for long missions

| Var | Why |
|---|---|
| `LOCALCODE_MAX_ITERATIONS` | Raise for long missions (e.g. 2400) — the 500 default silently killed two full runs (F90) |
| `CYNCO_BASH_TIMEOUT_MS` | Long test suites need more than the default |
| `CYNCO_PROBE_TIMEOUT_MS` / `CYNCO_MAX_PROBE_OVERRIDES` | See above |

## Operating rules learned the hard way

- **One mission = one brief = one fresh engine.** Child processes survive their parent on Windows; kill and restart, never reconnect (F7 and friends).
- **Forward slashes in brief paths** — bash eats backslashes (F5).
- **Give it time.** A driver showing `stuck=15` with Read activity is working, not stuck.
- Every failure gets an F-number — see [Failure Log Discipline](Failure-Log).
