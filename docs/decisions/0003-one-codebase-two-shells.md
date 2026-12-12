# ADR 0003: One codebase for the browser and the desktop app, synced through a local folder

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-08 |

## Context

People wanted a real desktop app (a dock icon, routines that run while it's closed, no terminal) and also the browser version they already used. Two apps drift apart, and two data stores confuse everyone.

## Decision

The desktop app is the same production build, served by Electron from its own local server, and that server reuses the same modules the Vite dev server runs as plugins. **The two must always behave the same**, which is a standing project rule. Data stays in step through `~/.kaziscript/sync` with a three-way merge, and a running desktop app reloads onto each new build.

## Options considered

| Option | Trade-off |
|---|---|
| Desktop only | Simpler, but it leaves out the browser workflow people already had. |
| Separate desktop codebase | Two codebases to keep in step, and they wouldn't stay in step. |
| One build, two shells, folder sync (chosen) | A single code path, with data the person can see on disk. |

## Consequences

Every change is checked in both shells. The merge had to be robust: an early first sync let an empty list win and blanked the Scout's waiting list. That led to the **join** rule for first syncs, counters that only go up, per-record merging for the Scout's keys and daily snapshots with restore.

## Where it lives

`server/sync.ts`, `src/lib/syncMerge.ts`, `src/services/sync.ts`, `electron/server.ts`, `tests/sync.test.ts`
