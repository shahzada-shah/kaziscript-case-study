# ADR 0009: Undo instead of "Are you sure?"

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-10 |

## Context

Confirmation dialogs train people to click Yes without reading, and they slow down every action to protect the rare mistake.

## Decision

Every reversible action (delete, edit, archive, bookmark, restore) acts at once and shows a toast at the bottom right with **Undo** for 8 seconds, a run-down bar and pause on hover. `⌘Z` outside text fields undoes the newest. Store deletes return their undo function, and new code uses one helper, `undoable(title, undo)`.

## Options considered

| Option | Trade-off |
|---|---|
| Confirm dialogs | Familiar, but slow, and ignored in practice. |
| Undo toasts (chosen) | Fast by default, forgiving when it matters. |

## Consequences

Some things can't be undone on purpose (removing a data-source key from the computer, signing out) and say so plainly.

## Where it lives

`src/store/toastStore.ts`, `src/lib/undoActions.ts`, `tests/undo.test.ts`
