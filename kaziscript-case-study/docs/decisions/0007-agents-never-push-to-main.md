# ADR 0007: Agents open pull requests and never push to main

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-09 |

## Context

Coding threads let a local model change a real repository. Local models can fix small bugs, but they also make confident mistakes. The repository's main branch is what ships.

## Decision

Coding threads work in a private **git worktree** on a `kazi/<slug>` branch. Checks (the repo's own lint, type check, tests and build) run in the macOS sandbox. Keep commits to the branch, and the result goes to GitHub as a **pull request**. Walls: a server-side push guard that refuses anything but `kazi/*`, a pre-push hook in the worktree, and **no merge code in the app at all**. A GitHub ruleset is recommended as a final wall.

## Options considered

| Option | Trade-off |
|---|---|
| Let the agent push after checks pass | Faster, but green checks don't mean the change is right. |
| PR-only, enforced in several places (chosen) | A person reviews every change, and no single bug in the app can bypass that. |

## Consequences

The same rule shaped how KaziScript itself was built: coding agents opened pull requests and a person merged them ([Engineering](../06-engineering.md#working-with-coding-agents)).

## Where it lives

`server/code/guard.ts`, `server/code/git.ts`, `server/code/checks.ts`, `server/code/github.ts`, `tests/codeGuard.test.ts`
