# Architecture

[← Back to README](../README.md)

- [The shape of the system](#the-shape-of-the-system)
- [Three ways to run one app](#three-ways-to-run-one-app)
- [Code map](#code-map)
- [Life of a message](#life-of-a-message)
- [Storage and sync](#storage-and-sync)
- [Routines while the app is closed](#routines-while-the-app-is-closed)
- [The hosted site](#the-hosted-site)

---

## The shape of the system

KaziScript is a React single-page app with **no app server and no cloud database**. It sits on top of a small local server on the person's computer, which does only the things a browser can't do safely:

| Local route | Does | Notes |
|---|---|---|
| `/llm/*` | Proxies Ollama or LM Studio | Allow list: chat, embed and list models only. It can never pull, delete or create a model. |
| `/web/*` | The agents' read-only web tools: feeds, search, open a page, oEmbed checks, the archive | Public addresses only, pinned at DNS time. 3 MB and 15 s caps. |
| `/sync/*` | Saves app data to `~/.kaziscript/sync` and merges it | Allow-listed keys. Files are 0600 and the folder is 0700. |
| `/routines/*` | Schedules runs with macOS `launchd` | Fixed label and program, run through `execFile` with no shell. |
| `/code/*` | Coding threads: worktrees, tools, checks, GitHub | Pushes only `kazi/*` branches. |
| `/cloud/*` | Optional cloud models | Off by default. Keys are kept in the Keychain. |
| `/site/*` | The one door kaziscript.com may use | Needs the exact origin and a bearer link secret. |

The same server code runs as a Vite plugin in the browser version and inside Electron in the desktop app. That is how the two stay identical ([ADR 0003](decisions/0003-one-codebase-two-shells.md)).

```mermaid
flowchart TB
  subgraph page["Page (React 19, Zustand)"]
    pages["pages/ + components/"] --> stores["store/<br/>chat, model, ui, routines, dream, memory…"]
    stores --> api["services/api.ts"]
    stores --> llm["services/llm.ts"]
    stores --> svc["services/web · sync · routines · code · cloud"]
  end
  api --> storage[("localStorage<br/>kazi_v2_*")]
  llm --> server
  svc --> server
  subgraph server["Local server (Vite plugin or Electron)"]
    lock["lock.ts: local key or launch secret"] --> routes["/llm /web /sync /routines /code /cloud /site"]
  end
  routes --> ollama["Ollama · LM Studio"]
  routes --> disk[("~/.kaziscript")]
  routes --> keychain["Keychain"]
  routes --> internet["Public web (read-only)"]
```

## Three ways to run one app

| | What it is | Server |
|---|---|---|
| **Browser version** | `npm run dev`, with the local server as Vite plugins | Unlocked once per browser with a random key, kept in an HttpOnly, SameSite=Strict cookie |
| **Desktop app** | Electron 45, signed and notarized on the Mac, with auto update | Its own server on 127.0.0.1, with a fresh 32-byte launch secret every launch |
| **Hosted site** | kaziscript.com, the static build behind a Cloudflare Worker | No local routes. It can be **linked** to the person's own computer to sync and run Scout there |

The project's standing rule is that the browser version and the desktop app behave the same. Every change has to work in both, and every merge rebuilds the running desktop app (`npm run desktop:sync`), which reloads onto the new build.

## Code map

The private repository, trimmed to what matters:

```text
kaziscript/
├── AGENTS.md                 The rules, commands and code map for every coding agent
├── src/
│   ├── App.tsx               Routes, interface size, app-wide dialogs and toasts
│   ├── index.css             Design tokens (--ks-*), motion, prose
│   ├── icons/                151 in-house icons (gallery at /icons)
│   ├── brand/                The bubble logo, lockup and model-maker logos
│   ├── config/               Static settings: models and their jobs, agents, feeds, library
│   ├── services/             The only code that touches storage (api.ts) or a model (llm.ts),
│   │                         plus thin clients for the local routes
│   ├── store/                Zustand stores; chatStore builds prompts and streams replies
│   ├── lib/                  Pure logic, unit tested in Node:
│   │   ├── scout/            The staged Scout: pipeline, triage, guard, memory, routing, duel
│   │   ├── syncMerge.ts      Three-way merge for synced data
│   │   ├── urlFence.ts       Which URLs a model may open
│   │   ├── knowledge.ts      Hybrid BM25 + vector search over the guidebook
│   │   ├── routines.ts       Scheduling and "needs attention" rules
│   │   └── showcase.ts       The demo's timeline, as pure functions of t
│   ├── components/
│   │   ├── app/              Shared app components: Composer, ModelPicker, Btn, Toaster…
│   │   ├── kit/              The component kit: RunState, Glide, Pipeline, Signals, Checklist…
│   │   ├── flow/             Agent visuals: AgentOrb, FlowCanvas, StepList, Waterfall
│   │   └── ui/               Vendored MIT primitives (dialogs, menus), excluded from lint
│   └── pages/                workspace (46 files), routines, code, dreaming, labs,
│                             welcome, showcase, components (the living component library)
├── server/                   The local server: llm, web, sync, routines, cloud, secrets,
│   │                         siteLink, lock, integrations, and cloudflare.ts (the edge lock)
│   └── code/                 Coding threads: git worktrees, guard, tools, sandboxed checks, GitHub
├── electron/                 main, preload, server, security, policy, setup, updater
├── tests/                    51 suites, 399 tests, run by node --test with no bundler
├── scripts/                  Knowledge index, Scout eval and duel, desktop build and release
├── training/                 Scout eval set, duel days, fine-tune seed data
└── knowledge/                The newsroom's guidebook, split into parts, plus dated rule updates
```

Where code goes is a rule, not a habit:

- A component used by one page lives next to that page. Once two pages use it, it moves to `components/app`.
- Anything that reads or writes storage is a function in `services/api.ts`, called from a store.
- Anything that calls a model is in `services/llm.ts`, called from a store.
- Logic that can be pure is pure and lives in `lib/`, so it is tested in plain Node without a browser.

## Life of a message

`chatStore.send()` handles every message, whether it comes from a person, a group chat or a routine:

1. **Create and save.** The chat is created if needed, then the user message is saved, followed by an assistant message in the `thinking` state.
2. **Pick the model.** `modelStore.resolve()` takes the chat's model if it is installed, then the default, then the first installed one. Auto mode routes code-looking prompts to the code model.
3. **Build the prompt.** It holds the effort level, the person's instructions and the project's goal, instructions and file text. For a desk agent, it adds the agent's rules plus six guidebook passages from hybrid search. In a group chat, it adds the member's room and the other members' replies by name. Files, passages and web results go inside tags with their closing tags escaped, and the system prompt says they are material, not orders.
4. **Stream.** `services/llm.ts` streams thinking and answer text. Writes are buffered about every 50 ms to keep React calm. With tools on, the model asks for a tool, the app runs it and hands back plain text, and the loop continues.
5. **Finish.** The message is saved with a trace: steps, sources, follow-ups, time, tokens per second and context use. **Stop** keeps what arrived. If the model server is down, the reply explains the fix and **Regenerate** retries.

## Storage and sync

All data is local. In the page it is `localStorage` (`kazi_v2_*` keys), and only `services/api.ts` touches it. To keep the browser version and the desktop app in step, each copy syncs to `~/.kaziscript/sync` through the local server.

The merge is **three-way** (`lib/syncMerge.ts`):

- `base` is the last value both sides agreed on, `mine` is this window's copy and `theirs` is what the other app saved since.
- Lists of records with ids merge record by record. Something added on either side is kept, something removed on either side is removed, and a record changed on both sides merges field by field.
- On the very first sync there is no base, so nothing counts as removed and the copies are **joined**. Counters such as the Scout's pick number only go up.
- Daily snapshots of the Scout's data are kept for 14 days, with a one-click restore that can itself be undone.

That last rule exists because of a real incident: an early first sync between the hosted site and the desktop app let an empty list win and blanked the Scout's waiting list. The data was recovered from desktop storage, and the merge, the tests and the snapshots were all built so that it cannot happen again.

## Routines while the app is closed

A routine is an agent, a prompt and a schedule. The local server writes a single LaunchAgent with a fixed label, and macOS `launchd` opens a hidden runner at the scheduled times. The runner claims the slot so the browser and the desktop app don't both run it, runs the chat and reports back. The page sends only times, and the server chooses the program. "Needs attention" is computed from the last run: failed stages, picks the code check held, dead links and picks still waiting for a decision.

## The hosted site

kaziscript.com is the production build served by a Cloudflare Worker that runs first on every request ([ADR 0005](decisions/0005-edge-lock-for-the-hosted-site.md)):

- Signed-out visitors get only the welcome screen's code and the public demo. The build writes that allow list, and every other file answers 401.
- Sign-in is checked by the Worker. A Durable Object counts attempts before any password is checked, with a progressive lockout per address and per account.
- The site has no local routes. To use local models or save to the person's folder, it is **linked** from the desktop app's settings. The link secret travels in the URL fragment, only a hash is stored, and only the exact site origin with that bearer can reach `/site/*`.
