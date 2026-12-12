# ADR 0001: Run every model on the person's own computer by default

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-05 |

## Context

The newsroom's drafts, leads and house rules are unpublished work. Hosted chatbots meant sending all of it to a third party, paying per use and having no control over which model answered. Open-weight models had become good enough for scouting, drafting and tool use on a well-specced Mac.

## Decision

Every reply comes from Ollama or LM Studio on the same computer, reached through a local proxy. There are no accounts, plans or daily limits inside the app. Models are kept few, with one job each (quick answers, code, agents, OCR, embeddings), and **Auto** routes each message to the right one. Cloud models came later, strictly opt-in ([ADR 0006](0006-cloud-models-opt-in-per-job.md)).

## Options considered

| Option | Trade-off |
|---|---|
| Hosted APIs only | Best raw quality, but data leaves the machine, costs grow with use and the app depends on someone else's uptime. |
| A self-hosted GPU server | Private, but an always-on box to run and secure for a small team. |
| Local first (chosen) | Private by default, free per call, works offline. It costs memory and speed, and quality has to be earned with evals. |

## Consequences

Setup has to be excellent, because a local-first app is useless until a model answers, which is why first run finds existing models and suggests sizes for the computer's memory. Quality can't be assumed, so the Scout is measured ([ADR 0011](0011-measure-the-scout.md)). Speed is measured per model on each computer and shown in the status strip.

## Where it lives

`services/llm.ts`, `config/models.ts` (jobs and Auto routing), `server/llm.ts` (the proxy allow list), first-run setup in `electron/setup.ts`
