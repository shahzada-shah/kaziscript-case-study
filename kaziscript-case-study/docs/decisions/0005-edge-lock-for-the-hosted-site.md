# ADR 0005: Lock the hosted site at the edge, not in the app

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-09 |

## Context

The repo was connected to Cloudflare to host kaziscript.com. A static single-page app has every page's code in public files, including the newsroom's guidebook index. A sign-in screen alone would only hide the UI, not the code or the data.

## Decision

A Cloudflare Worker runs before every request. Signed out, a visitor can fetch only the welcome screen's code and the public demo, from an allow list the build writes, and everything else answers 401. Paths are decoded and normalized before the check. A Durable Object counts sign-in attempts before any password check, with progressive lockouts per address and per account.

## Options considered

| Option | Trade-off |
|---|---|
| Cloudflare Access | Strong, but it puts a third-party login in front of a product whose welcome screen and demo are meant to be seen. |
| A client-side sign-in | Cosmetic: the code and data would still be public. |
| A Worker lock with a build-generated allow list (chosen) | Real protection, while the welcome screen and the demo stay public. |

## Consequences

Every new public page has to be added to the allow list on purpose, as the demo was. The lock is fuzzed with 10,000 path spellings in tests.

## Where it lives

`server/cloudflare.ts`, `wrangler.jsonc`, `vite.config.ts` (lock-allow roots), `tests/siteLock.test.ts`
