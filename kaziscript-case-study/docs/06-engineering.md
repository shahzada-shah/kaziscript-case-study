# Engineering

[← Back to README](../README.md)

- [Stack](#stack)
- [Quality gates](#quality-gates)
- [Testing strategy](#testing-strategy)
- [Working with coding agents](#working-with-coding-agents)
- [Build log](#build-log)

---

## Stack

| Layer | Choice | Why |
|---|---|---|
| UI | React 19, TypeScript 5.9 (strict), Tailwind CSS 3 with design tokens | A small, typed, boring core. Tokens keep the look consistent |
| State | Zustand 5 | Plain stores with actions and no boilerplate. Easy to test outside React |
| Routing | React Router 7, with lazy-loaded pages | The welcome screen and the public demo download nothing from the workspace |
| Build | Vite 7, with the local server as Vite plugins | One server for dev and the browser version; the same modules run inside Electron |
| Desktop | Electron 45 with fuses, electron-builder, electron-updater | Signed, notarized and auto-updating on the Mac |
| Edge | Cloudflare Workers with a Durable Object | The hosted site's lock and brute-force guard |
| Models | Ollama or LM Studio, local by default; Claude, OpenAI and Gemini optional | Local first, cloud by opt-in |
| Markdown | react-markdown and remark-gfm, raw HTML off | Safe rendering of model output |

The whole app has ten runtime dependencies.

## Quality gates

Every pull request runs **lint, the strict type check (app and node configs), the full test suite and a production build** in CI. Nothing merges red. A Cloudflare preview build also runs for every branch.

The pull request template asks for:

- lint, tests and build passing with no warnings;
- touched screens checked in the browser at Compact and Regular size and at phone width;
- correct behaviour with the local model running, and a helpful failure without it;
- the same behaviour in the browser and the desktop app, with auto-sync still working;
- storage only through `services/api.ts` and model calls only through `services/llm.ts`;
- docs updated where behaviour changed.

## Testing strategy

**399 tests in 51 suites**, run by `node --test` directly on TypeScript. There is no bundler or test framework to configure, and the suite finishes in seconds.

- **Pure logic is the default.** Anything that can be a pure function is one, and it lives in `lib/`. The Scout's triage, guard, routing, memory and duel scoring; the sync merge; the URL fence; routine scheduling; mention parsing; and the demo's whole timeline are all tested in plain Node.
- **Real servers for security.** The security suites start the real desktop server, the real dev server and a lenient file server, then attack them over HTTP ([Security](04-security.md#how-it-is-tested)).
- **Fuzzing where it counts.** The edge lock is tried against 10,000 path spellings.
- **Evals for model behaviour.** Unit tests can't tell you whether a model is good, so the Scout has a labelled eval set and a duel ([ADR 0011](decisions/0011-measure-the-scout.md)), and the guidebook search has its own retrieval eval.
- **Screenshots for UI.** Every visual change was checked with headless Chromium screenshots at real Mac sizes, and the screenshots were shared for review before merge.

## Working with coding agents

I built KaziScript as a lead working with a team of AI coding agents (Claude Code). I owned the product, the design calls and the review, and the agents did much of the typing. A few rules made that work:

1. **One rules file.** `AGENTS.md` is the single source of rules, commands and the code map for every agent. Taste becomes rules there, written down the moment it is decided ("no focus rings", "colour is for status", "storage only through `api.ts`"), so it doesn't depend on any one session remembering it.
2. **Small pull requests, one goal each.** A hundred and one of them in eight days. Each had screenshots, a checklist and green CI before merge.
3. **Hard boundaries the agents can't argue with.** Lint rules, a strict type check, two service boundaries and tests that fail loudly. An agent can't quietly add an icon library or call `localStorage` from a page.
4. **Agents never merge.** They open pull requests, and I merge. The product enforces the same rule for its own coding agents ([ADR 0007](decisions/0007-agents-never-push-to-main.md)).
5. **Production follows main automatically.** After every merge, the Mac pulled main, restarted the local server without cutting off a running reply, and rebuilt the desktop app.

## Build log

Eight days, from the first redesign to the public demo. Highlights:

| Date (2026) | Shipped |
|---|---|
| **Dec 5** | Redesign onto a token-based dark shell. Switched to local models only. Agent rules file. Dependency audit to zero |
| **Dec 6** | 11 desk agents with guidebook retrieval and a draft checker. Web tools and the Scout. Daily scout. The staged Scout with an eval scorecard |
| **Dec 7** | Component library. Read-only data sources (Sanity, Supabase). Design-system pass. Scout picks with numbering and routing |
| **Dec 8** | Custom agents. Projects side pane. The Library. Dreaming (overnight memory). Electron desktop app with first-run model setup. Security hardening of the desktop app. Typography and icon set. Desktop and browser auto-sync |
| **Dec 9** | Routines on launchd. Group chats. Hosted site on Cloudflare with the edge lock and brute-force guard. Coding threads (PR-only). Model auto-detect. The Scout duel |
| **Dec 10** | Motion kit. Toasts with Undo everywhere. Linking kaziscript.com to the person's own computer |
| **Dec 11** | Sync merge hardening with daily snapshots. Cloud models (opt-in, Keychain, caps). Scout on the hosted site via the link |
| **Dec 12** | The self-playing recruiter demo, the welcome trailer and the agent lanes |
