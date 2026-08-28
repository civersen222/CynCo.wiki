# CynCo — Cybernetic Collaborator

**AI coding assistant that runs entirely on your GPU. Zero API costs. Your data never leaves your machine.**

Inspired by Stafford Beer's Viable System Model and Project Cybersyn. This wiki covers how we run and supervise CynCo; the [README](https://github.com/civersen222/CynCo#readme) is the front door.

## Pages

| Page | What it covers |
|---|---|
| [Model Serving](Model-Serving) | The Qwen3.8-27B NVFP4+MTP recipe: measured throughput, context, template gotchas |
| [Mission Harness](Mission-Harness) | Unattended long-horizon missions: dispatch, driver, in-loop probe |
| [Outcome Ledger](Outcome-Ledger) | The labeled per-mission dataset and its labeling rules |
| [Calibrated-Gate Supervision](Calibrated-Gate-Supervision) | Sealed gates, Rule-11 calibration, wave policy, measured economics |
| [Governance (VSM)](Governance-VSM) | The enforced S1–S5 policy engine and the dashboard |
| [Failure Log Discipline](Failure-Log) | F-numbers: never fail the same way twice |

## The one-paragraph version

A frontier model supervises; a locally hosted 27B model generates. Missions are dispatched as one long brief, run unattended to a marker commit, and graded at a sealed, pre-calibrated gate. Every mission appends a labeled row to an outcome ledger. Over the five CivKings redesign campaigns (2026-08), all five passed their sealed gates, $1 of frontier supervision oversaw ~$1.39 of displaced generation, and that generation ran locally for ~$9.34 of electricity — ~349× cheaper than API pricing ([paper](https://github.com/civersen222/CynCo/blob/main/docs/supervision-economics-paper.md)).
