# ADR 0011: Measure the Scout before trusting it

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-06 |

## Context

Scouting was the newsroom's daily job, run on a hosted chatbot. Replacing it with a local model only makes sense if the local one is at least as good, and "it looks fine" is not a measure.

## Decision

A labelled eval set from the newsroom's own decisions, with **false ready** (a lead marked ready that a person would hold or reject) as the main metric, targeted at zero. A daily **duel** scores both scouts on the same day's real stories. The bar for replacing the hosted scout was set in advance: **five live days matching or beating it**. Every Send, Hold and Reject in the app becomes training data for a later on-device fine-tune.

## Options considered

| Option | Trade-off |
|---|---|
| Ship it and see | How most AI features go out, and how trust gets lost. |
| Evals plus a live duel with a pre-set bar (chosen) | Progress is a number, and the decision to switch over is made before the results are in. |

## Consequences

The Scout was re-architected around what the evals exposed: the model judges and the code does the bookkeeping ([Agents & the Scout](../03-agents-and-the-scout.md#the-scout)).

## Where it lives

`src/lib/scout/scoutTriage.ts`, `src/lib/scout/scoutDuel.ts`, `scripts/scout-eval.ts`, `scripts/scout-duel.ts`, `training/`
