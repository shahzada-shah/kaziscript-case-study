# ADR 0012: Build the demo as a pure function of time

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-11 |

## Context

Recruiters, hiring managers and sponsors can't sign in, and a screen recording goes stale with every design change. The demo had to show the real interface, stay current and run the same way on every screen.

## Decision

`/showcase` renders the app's real components from a scripted timeline. **Every frame is a function of `t`**: scenes, the pretend pointer, toasts, menus and the agent lanes are computed from elapsed time by pure functions in one file, which is unit tested. The pointer aims at elements tagged `data-aim` and sets `data-hot` on them, so hover styles behave as they do for a person. It uses invented sample subjects and no stores, models or data, so it can be public.

## Options considered

| Option | Trade-off |
|---|---|
| A video | Easy, but stale after the next design change, and it can't adapt to the screen. |
| A live sandbox account | Real, but it exposes the app and depends on a model being up. |
| A scripted, pure timeline (chosen) | Always current, deterministic, testable and safe to show anyone. |

## Consequences

Scrubbing, pausing and jumping to a chapter come for free. The welcome screen's trailer is the same timeline, started at the Agents chapter.

## Where it lives

`src/lib/showcase.ts`, `src/pages/showcase/`, `tests/showcase.test.ts`
