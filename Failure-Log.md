# Failure Log Discipline

Every harness/supervision failure gets an **F-number**, a dated entry with *where / how / why / fix*, in [docs/cynco-failure-log.md](https://github.com/civersen222/CynCo/blob/main/docs/cynco-failure-log.md). The rule: **never fail the same way twice.** A failure that isn't written down will be re-paid.

## Why it works

- The log is consulted before authoring new harness pieces — several entries end with a standing rule (e.g. Rule 11: calibrate every gate on BASE and a perturbed BASE before dispatch, adopted after four stages were lost to uncalibrated gates).
- Entries cite exact files, commits, and the measured evidence, so a future reader can check whether the failure mode is still possible.
- Regression tests are preferred over prose: when a protocol skew between the driver and the engine cost a run, the fix included a test that sends the *exact* frame the driver builds and asserts the engine accepts it.

## Sample entries (the flavor, not the list)

- **F5** — bash eats backslashes in brief paths; dispatch with forward slashes.
- **F7** — zero-tool fast-fail: a mission that never calls a tool is dead; detect and close it.
- **F38** — `git log` is not the history, it is the history that *survived*; the ledger's `history` field reads the reflog to say whether the surviving history is all of it.
- **F57** — absence vs zero: fields that can't distinguish "nobody counted" from "counted zero" get read wrong; `null` means unmeasured everywhere.
- **F90** — the 500-iteration default silently killed two full runs; raise `LOCALCODE_MAX_ITERATIONS` for long missions.
- **F91** — checkpoint host-RAM cost is affine, not proportional; deriving the cache budget from one observation read the intercept as a slope and killed llama-server.
- **F92** — compaction summaries came back truncated for weeks: a side query sent `max_tokens=200` with reasoning on. Measured, then fixed.

The current log runs past F130. Each one is a failure mode the harness can no longer have silently.
