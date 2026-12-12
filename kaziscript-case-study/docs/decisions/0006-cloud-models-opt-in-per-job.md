# ADR 0006: Cloud models only by opt-in, per job, with keys in the Keychain and spend caps

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-11 |

## Context

Some tasks benefit from frontier models (Claude, OpenAI, Gemini). But a cloud call sends data out and costs money, and a background job that quietly uses the cloud breaks the product's main promise.

## Decision

Cloud is **off by default** and turned on **per job**. Keys live in the macOS Keychain (passed on stdin, never on the command line), are checked with the provider before they are kept and are never returned to the page. Calls go only to fixed provider addresses, under a monthly cap per provider, estimated from list prices, with unknown models priced high so the cap trips early. The Scout, routines, Dreaming, coding threads and the guidebook are refused in code. The first send asks for confirmation, and cloud replies are marked.

## Options considered

| Option | Trade-off |
|---|---|
| A global cloud switch | Too blunt: turning it on for one task would turn it on for background jobs too. |
| Per job, with caps (chosen) | The person decides exactly what leaves the machine and what it can cost. |

## Consequences

More settings to explain, but no surprises on a bill and no silent data leaving the computer.

## Where it lives

`server/cloud.ts`, `server/secrets.ts`, `src/lib/cloud.ts`, `tests/cloud.test.ts`
