# Calibrated-Gate Supervision

The supervision method behind the CivKings campaigns, written up in full in [docs/supervision-economics-paper.md](https://github.com/civersen222/CynCo/blob/main/docs/supervision-economics-paper.md). The split: a frontier model **supervises** (briefs, gates, grading — never editing the supervised code); the local model **generates**.

## The discipline

1. **Contract first.** Success is authored as numbered assertions, each a runnable command. The brief quotes the contract verbatim; the sealed gate implements it 1:1 plus **undisclosed seeds**.
2. **Gates are sealed.** Gate scripts live *outside* the supervised repository (`~/.cynco/heldout/...`); their SHA-256 hashes are recorded in the campaign log before dispatch.
3. **Calibrate before dispatch (Rule 11).** Run the gate on the pinned BASE commit — it must **FAIL cleanly** (every check prints FAIL, zero crashes, zero false-passes) — and against a **cheat-stub perturbation** (trivial fake implementations) — the discriminating sub-checks must still FAIL. Record both outputs before dispatching.
4. **Wave policy.** On a MISS, write a cut brief quoting the gate's FAIL lines **verbatim**, commit it, redispatch. Max 2 cuts (3 waves) per campaign.
5. **Verdict.** The ledger row must show `landed && verified === true`; the supervisor additionally re-runs the sealed gate by hand, runs a mutation sweep over the wave's diff, and does a visual check of rendered output.

## Why the two calibration runs are load-bearing

- A gate that **errors on the base commit** measures nothing — it would "fail" any tree.
- A gate a **trivial stub can pass** measures nothing — it cannot discriminate real work from fakery.

Four stages were lost before this became a hard rule. C5's stub was even designed to pass all the count checks — the gate still caught it via liveness discriminators: counts a gate would take at face value are caught by the checks that watch the world move.

## Measured result (C1–C5, 2026-08-24 → 2026-08-28)

All five campaigns passed their sealed gates. Real frontier spend vs API-priced displaced generation (`scripts/supervision-economics.mjs`):

> $1 of frontier supervision oversees ~$1.39 of displaced generation; the displaced generation itself ran locally for ~$9.34 of electricity — **~349× cheaper** than API-priced generation. Sensitivity band on the ratio: ~$1.0–1.4.

Supervision spend is separated from *development* spend (building the harness is not oversight) by a classifier in the economics script.
