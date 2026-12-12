# ADR 0004: No cloud database, even for multiple users

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-09 |

## Context

With more people interested, the obvious move was a hosted database (Supabase was already a read-only data source for the newsroom). The goal, though, was the same experience for everyone, secure and local to each person's machine: their own models, their own optional keys, their own data.

## Decision

No shared database. Each person's data lives on their computer (browser storage plus `~/.kaziscript/sync`). The hosted website reaches a person's data only by **linking** to their own computer ([Desktop and web](../07-desktop-and-web.md#linking-the-site-to-your-computer)).

## Options considered

| Option | Trade-off |
|---|---|
| Supabase or Firebase | Quick to add multi-user features, but it turns a private tool into a data-holding service with all the duties that come with that. |
| Local only, with a link from the site (chosen) | No server-side data to breach, and the person owns their files. |

## Consequences

Sharing between people is not built. Search over saved chats (retrieval across the folder) is planned as a local feature, not a cloud one.

## Where it lives

`server/siteLink.ts`, `src/store/siteLinkStore.ts`
