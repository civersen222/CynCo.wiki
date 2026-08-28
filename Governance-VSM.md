# Governance (VSM)

CynCo's governance is Stafford Beer's Viable System Model implemented and **enforced** in code — not advisory. Authoritative source: `engine/s5/ruleBasedS5.ts` and the README's [Enforced Governance](https://github.com/civersen222/CynCo#enforced-governance-vsm-s1-s5) section.

## S5 policy engine

21 tiered rules: **7 Critical** (auto-enforced, no approval), **10 Warning** (surfaced to the TUI), **4 Info** (journaled for training). Criticals include the kill switch on consecutive tool failures, doom-loop breaking, context-overflow compaction, GPU-exhaustion spawn blocking, and the 4-tier stuck-loop escape (signal → tool restriction → forced reflection → hard halt).

Rule weights adjust across sessions from outcomes: positive outcomes strengthen rules, user dismissals weaken them.

## The training loop

Every S5 decision is journaled with the full governance snapshot, a `decisionId`, the `ruleIds` that fired, and the rules that fired and were **overridden** (`rejected` — the only negative examples the rule engine produces). Per-decision outcomes are written afterwards from the *measured* change in stuck-turns and tool-success-rate; when neither is available the outcome is written `unknown`, never defaulted into a verdict.

Goal: a LoRA adapter that makes better governance decisions than the hand-coded rules, validated A/B against them before replacing anything.

## Contract enforcement

Every user message auto-creates a Definition-of-Done contract; the model cannot stop until the assertions pass (up to 5 enforcement rounds). Mission briefs raise this to full DoD gates — see [Calibrated-Gate Supervision](Calibrated-Gate-Supervision).

## Dashboard

The engine prints its dashboard URL at startup (bridge port + 1; `http://localhost:9161` at the default). Five tabs — Chat, Governance (live VSM signals, prediction tracker, S5 decision log), Brain (thinking stream, per-token entropy, optional activation-lens concept workspace), History, Config (all 26 governance parameters with declared bounds).
