# ADR 0010: In-house icons and tokens, monochrome by default

[← All decisions](README.md)

| Status | Date |
|---|---|
| Accepted | 2026-12-07 |

## Context

Stock icon libraries and ad-hoc colours are the fastest way for a product to look generic. The aim was the calm, premium feel of a modern code editor.

## Decision

151 icons drawn in-house in one stroke style, with no icon libraries. Every colour is a token (no raw hex in components), and colour is kept for status, with a monochrome interface otherwise. Model makers' logos are the one exception, shown as one-colour silhouettes in the model menu. The rules are written into the design spec and the agents' rules file.

## Options considered

| Option | Trade-off |
|---|---|
| An icon library and a component kit's theme | Quick, and recognizably stock. |
| Own icons and tokens (chosen) | Slower at first, then every screen matches without effort. |

## Consequences

New icons have to be drawn. In return, consistency is enforced by structure, not by memory.

## Where it lives

`src/icons/`, `src/index.css`, `tailwind.config.js`, the design spec
