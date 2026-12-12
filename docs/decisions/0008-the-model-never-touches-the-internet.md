# ADR 0008: The model never touches the internet: the app runs its tools

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-06 |

## Context

The Scout has to read news sites, search and confirm sources. Any page it reads could carry instructions aimed at the model (prompt injection), and the computer it runs on can reach private services (the model server, the router, the dev server).

## Decision

The model only **asks** for a tool. The app runs it on the person's computer and returns plain text. Every result is fenced in the prompt, the model can only open URLs it was shown, and the fetcher accepts only public addresses, checked again in the connection's own DNS lookup and on every redirect.

## Options considered

| Option | Trade-off |
|---|---|
| Give the model a browser or fetch tool directly | Flexible, but one injected page could make it exfiltrate data or probe the network. |
| App-run tools with fences (chosen) | Every request the model causes goes through code that can say no. |

## Consequences

Tools are a fixed, reviewed list. Adding a tool means adding a fence and a test. Reviews found two real bypasses (IPv4-in-IPv6 addresses and time-of-check DNS), and both are now tested.

## Where it lives

`server/web.ts`, `src/lib/webTools.ts`, `src/lib/urlFence.ts`, `tests/webFence.test.ts`
