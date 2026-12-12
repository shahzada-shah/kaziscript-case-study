# ADR 0002: No app server, and exactly two boundaries: storage and models

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-05 |

## Context

A single-person-to-small-team tool doesn't need a backend, and a backend is the most expensive thing to secure and run. But without one, code that touches storage or a model tends to spread into every component, and that becomes impossible to change.

## Decision

The app is a single-page React app on top of a small local server for the few things a browser can't do safely. Inside the page there are exactly two boundaries: **all storage goes through `services/api.ts`** and **all model calls go through `services/llm.ts`**, each called only from stores. Pages read stores, and pure logic lives in `lib/`.

## Options considered

| Option | Trade-off |
|---|---|
| A Node or Python backend with a database | Familiar, but it adds a server to deploy, authenticate and secure, and it pulls the data off the person's computer. |
| Direct calls from components | Fast to write and painful to change. Every new storage rule would mean a hunt through the codebase. |
| Two strict boundaries (chosen) | Moving from localStorage to a synced folder, adding cloud models or changing the model server each touched one file. |

## Consequences

The boundaries are in the agents' rules file and the PR checklist. Adding sync, the hosted-site link and cloud models later needed no rewrite of pages.

## Where it lives

`src/services/api.ts`, `src/services/llm.ts`, `AGENTS.md`, the PR template
