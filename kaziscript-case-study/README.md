<div align="center">

<img src="assets/logo.svg" width="72" alt="KaziScript logo" />

# KaziScript

**An AI agent workspace that runs from your own hardware up to the best cloud models.**

Agents that scout, draft, check, ask before they act and learn from every decision, with retrieval over your own knowledge.<br/>
Local models by default, cloud models mixed in per job, in a browser app, a signed desktop app and a hosted site.<br/>
First deployed on a live newsroom desk. Built to take on email, sports scouting and the manual work in between.

<br/>

![React 19](https://img.shields.io/badge/React-19-0e0e10?style=flat-square&logo=react&logoColor=ececed)
![TypeScript 5.9](https://img.shields.io/badge/TypeScript-5.9_strict-0e0e10?style=flat-square&logo=typescript&logoColor=ececed)
![Vite 7](https://img.shields.io/badge/Vite-7-0e0e10?style=flat-square&logo=vite&logoColor=ececed)
![Electron 45](https://img.shields.io/badge/Electron-45-0e0e10?style=flat-square&logo=electron&logoColor=ececed)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-0e0e10?style=flat-square&logo=cloudflare&logoColor=ececed)
![Ollama](https://img.shields.io/badge/Ollama-local_models-0e0e10?style=flat-square&logo=ollama&logoColor=ececed)
![Tests](https://img.shields.io/badge/tests-399_passing-0e0e10?style=flat-square&logoColor=ececed)

**[▶ Watch the live demo](https://kaziscript.com/showcase)** &nbsp;·&nbsp; plays by itself in the browser, no sign-in

[**The platform**](docs/00-the-platform.md) · [**Product tour**](docs/01-product-tour.md) · [**Architecture**](docs/02-architecture.md) · [**Agents & the Scout**](docs/03-agents-and-the-scout.md) · [**Security**](docs/04-security.md) · [**Design system**](docs/05-design-system.md) · [**Engineering**](docs/06-engineering.md) · [**Decisions**](docs/decisions/README.md)

<br/>

<img src="assets/agent-lanes.gif" width="100%" alt="Six agents working in parallel lanes. The desk lead hands out the morning's work, Fact check stops to ask a person, and the work joins back for the final edit." />

<sub>The Agents chapter of the built-in demo: the desk lead forks the morning to five agents, Fact check stops to ask a person, and the work joins back for the final edit. <a href="assets/agent-lanes.mp4">Watch it as video</a>.</sub>

</div>

<br/>

> [!NOTE]
> This is the **case study** for KaziScript. The product's source lives in a private repository. This repo documents what was built, how it fits together and why each major decision was made, with real numbers from the codebase. A walkthrough of the code is available on request.

<br/>

## At a glance

<table>
<tr>
<td align="center" width="25%"><h3>101</h3><sub>pull requests merged<br/>in eight days</sub></td>
<td align="center" width="25%"><h3>56k</h3><sub>lines of TypeScript<br/>(excluding vendored UI)</sub></td>
<td align="center" width="25%"><h3>399</h3><sub>automated tests<br/>across 51 suites</sub></td>
<td align="center" width="25%"><h3>31</h3><sub>documented security layers,<br/>each with its own test</sub></td>
</tr>
<tr>
<td align="center"><h3>3</h3><sub>ways to run it: browser,<br/>desktop app, hosted site</sub></td>
<td align="center"><h3>5 + 3</h3><sub>local model jobs plus Claude,<br/>OpenAI and Gemini, per job</sub></td>
<td align="center"><h3>151</h3><sub>in-house icons,<br/>zero icon libraries</sub></td>
<td align="center"><h3>0</h3><sub>chats sent to a cloud<br/>service by default</sub></td>
</tr>
</table>

<br/>

## Why it exists

Most AI tools make you pick a side. Hosted assistants are powerful, but your data, your costs and your workflow live in someone else's service, and every conversation starts from zero. Local models keep things private, but usually come as a bare chat box with no agents, no schedule, no memory and no way to get better.

KaziScript is one workspace for both, built around how real work gets done:

- **From your hardware to the cloud.** Local models run on your own machine by default, one job each. Claude, OpenAI and Gemini join per job when a task needs them, with their premium features, a spend cap and keys kept in your Keychain. Same agents, tools, memory and history either way.
- **Agents that do the repetitive work.** Routines run on a schedule, even with the app closed. Staged pipelines let the model judge while code does the bookkeeping, and every agent stops and asks when it should.
- **Knowledge and learning built in.** Retrieval over your own documents gives agents your rules on day one. Every decision you make becomes labelled training data, and changes only go live when an eval proves they help.
- **One engine, many desks.** It was proven first on a live newsroom (KAZI Magazine), where it is taking over daily scouting, drafting and fact checks from a hosted chatbot. The same parts fit an inbox, a sports-scouting department or any manual process that follows gather → judge → draft → check → ask.

<br/>

## One engine, many desks

| Desk | The same parts, pointed at | Status |
|---|---|---|
| **Newsroom** | 39 feeds → staged Scout → picks you Send, Hold or Reject → house-style drafts → fact check | **Live, in daily use** |
| **Email** | Inbox → sort by urgency → replies drafted in your voice from your past replies → you approve every send | Same parts, needs a mail tool |
| **Sports scouting** | Match reports, stats and highlights → score prospects against a rubric → watch list → weekly report | Same pipeline as the news Scout |
| **Manual and back-office** | Checklists, data entry, reconciliations → a routine runs them → code checks the output → a person signs off | Same parts |
| **Code** | A bug → private worktree → sandboxed checks → a pull request, never a push to main | **Live** |

How the parts generalize, the local-to-cloud model mix, and the RAG and training loop: [**The platform →**](docs/00-the-platform.md)

<br/>

## The product in six chapters

The site ships with a self-playing, scripted demo of the real interface ([`/showcase`](docs/01-product-tour.md#the-self-playing-demo)), built for exactly this audience. Every frame is a pure function of time, so it plays the same way on every screen.

<table>
<tr>
<td width="50%"><img src="assets/tour/1-ask.jpg" alt="Ask" /><br/><b>Ask.</b> A new chat, a model and effort picked from the menu, a house-style brief written on this computer, then bookmarked with Undo.</td>
<td width="50%"><img src="assets/tour/2-scout.jpg" alt="Scout" /><br/><b>Scout.</b> The daily scout reads the feeds, sorts and scores every lead, checks every link and files a report with numbered picks.</td>
</tr>
<tr>
<td><img src="assets/tour/3-agents.jpg" alt="Agents" /><br/><b>Agents at work.</b> Six agents in parallel lanes, each with its own model and context window. When one is unsure, it stops and asks.</td>
<td><img src="assets/tour/4-group.jpg" alt="Group chat" /><br/><b>Group chat.</b> The editor, the fact checker and the search agent answer in turn in one conversation, each in its own role.</td>
</tr>
<tr>
<td><img src="assets/tour/5-routines.jpg" alt="Routines" /><br/><b>Routines.</b> Jobs run overnight through macOS launchd, even with the app closed. In the morning you keep or skip what the memory pass suggests.</td>
<td><img src="assets/tour/6-code.jpg" alt="Code" /><br/><b>Code.</b> A coding thread fixes a bug in a private worktree, runs the checks in a sandbox and opens a pull request. It never pushes to main.</td>
</tr>
</table>

More screens, including first-run model setup, the command palette and the phone layout: [**Product tour →**](docs/01-product-tour.md)

<br/>

## Architecture

There is no app server. The React app talks to a **small local server on the same computer** (the Vite dev server, or Electron's own server in the desktop app), which proxies the model, runs the agents' read-only web tools, syncs data to a local folder and schedules routines. The hosted site at kaziscript.com is the same static build behind a Cloudflare Worker that locks it to invited accounts.

```mermaid
flowchart LR
  subgraph device["The person's computer"]
    direction LR
    ui["React 19 app<br/>browser or Electron"] --> stores["Zustand stores"]
    stores --> api["services/api.ts<br/>the only storage code"]
    stores --> llm["services/llm.ts<br/>the only model code"]
    api --> ls[("Browser storage")]
    llm --> local["Local server<br/>/llm /web /sync /routines /code"]
    local --> ollama["Ollama or LM Studio"]
    local --> folder[("~/.kaziscript/sync")]
    local --> keychain["macOS Keychain"]
    launchd["launchd"] -.-> local
  end
  local -- "read-only, public addresses only" --> web["Public web<br/>feeds, pages, oEmbed"]
  local -. "off by default, per job, capped" .-> cloud["Claude · OpenAI · Gemini"]
  site["kaziscript.com<br/>Cloudflare Worker + Durable Object"] -. "linked: origin + bearer" .-> local
```

Two rules hold the whole codebase together: **storage goes only through `services/api.ts`, and model calls go only through `services/llm.ts`.** Everything else is pages, stores and pure helpers. [**Architecture →**](docs/02-architecture.md)

<br/>

## Engineering highlights

| Area | What and why |
|---|---|
| **Local and cloud, mixed per job** | Local models on your hardware by default, with Auto routing per message. Claude, OpenAI and Gemini sit in the same menu, switched on per job, with streamed adaptive thinking on Claude, keys in the Keychain, monthly caps and private jobs kept local in code. [ADR 0006](docs/decisions/0006-cloud-models-opt-in-per-job.md) |
| **RAG plus a learning loop** | Hybrid BM25 + vector retrieval embedded on-device, a memory of every decision, editable skills and an eval gate: a proposed improvement goes live only if it raises the score. Labelled data is kept ready for on-device fine-tuning. [Platform →](docs/00-the-platform.md#rag-and-training-data-a-loop-that-learns) |
| **Local-first, two shells, one app** | The browser version and the Electron desktop app are one codebase that must behave identically. They share data through a three-way merge into `~/.kaziscript/sync`, and a running desktop app hot-reloads onto each new build. [ADR 0003](docs/decisions/0003-one-codebase-two-shells.md) |
| **Agents with real tools, fenced** | Agents browse through tools the app runs, never the model directly. Fetches are pinned to public addresses at DNS time, so rebinding and IPv6-mapped tricks fail. Pages the model reads can't make it open a URL it invented. [Agents →](docs/03-agents-and-the-scout.md) |
| **Measured, not vibes** | The Scout has a labelled eval set (target: zero false "ready" calls) and a daily duel against a hosted frontier model's scout. "Beats it" is defined as five live days matching or beating it. |
| **Security as a tested artifact** | 31 layers against six named threats, from launch secrets and CSP headers to Electron fuses and notarized builds. A test suite attacks the real server over HTTP, and the site lock is fuzzed with 10,000 path spellings. [Security →](docs/04-security.md) |
| **Agents never push to main** | Coding threads work in git worktrees on `kazi/*` branches, behind a pre-push hook and a server-side guard. Checks run in the macOS sandbox, and the app contains no merge code at all. [ADR 0007](docs/decisions/0007-agents-never-push-to-main.md) |
| **A design system with opinions** | Tokens only, no raw hex. A monochrome palette where colour means status. An in-house icon set, a rem type scale that follows the interface-size setting, and a motion kit. No focus rings or autofill, by spec. [Design →](docs/05-design-system.md) |

<br/>

## Key decisions

Each major choice is written up as an architecture decision record, with its context, the options weighed and its consequences.

| # | Decision |
|---|---|
| [0001](docs/decisions/0001-local-models-first.md) | Run every model on the person's own computer by default |
| [0002](docs/decisions/0002-no-app-server-two-boundaries.md) | No app server, and exactly two boundaries: storage and models |
| [0003](docs/decisions/0003-one-codebase-two-shells.md) | One codebase for the browser and the desktop app, synced through a local folder |
| [0004](docs/decisions/0004-no-cloud-database.md) | No cloud database, even for multiple users |
| [0005](docs/decisions/0005-edge-lock-for-the-hosted-site.md) | Lock the hosted site at the edge, not in the app |
| [0006](docs/decisions/0006-cloud-models-opt-in-per-job.md) | Cloud models only by opt-in, per job, with keys in the Keychain and spend caps |
| [0007](docs/decisions/0007-agents-never-push-to-main.md) | Agents open pull requests and never push to main |
| [0008](docs/decisions/0008-the-model-never-touches-the-internet.md) | The model never touches the internet: the app runs its tools |
| [0009](docs/decisions/0009-undo-over-confirm.md) | Undo instead of "Are you sure?" |
| [0010](docs/decisions/0010-in-house-icons-and-tokens.md) | In-house icons and tokens, monochrome by default |
| [0011](docs/decisions/0011-measure-the-scout.md) | Measure the Scout before trusting it |
| [0012](docs/decisions/0012-demo-as-a-pure-function-of-time.md) | Build the demo as a pure function of time |

<br/>

## How it was built

KaziScript was built in about a week of focused work, December 5 to 12, 2026: 101 merged pull requests, each one gated by lint, a strict type check, the test suite and a production build in CI.

I designed the product, set the rules and reviewed every change. Much of the implementation was done with AI coding agents (Claude Code) working from a single rules file, [`AGENTS.md`](docs/06-engineering.md#working-with-coding-agents), and a pull request checklist, the same way a lead works with a team. Every visual change shipped with screenshots, and every merge updated the running desktop app automatically. [**Engineering →**](docs/06-engineering.md)

<br/>

## Repository map

```text
.
├── README.md                     You are here
├── assets/
│   ├── agent-lanes.gif / .mp4    The hero animation
│   ├── tour/                     The six demo chapters
│   └── *.jpg                     First run, command palette, phone, showcase
└── docs/
    ├── 00-the-platform.md        One engine, many desks; local to cloud; RAG and learning
    ├── 01-product-tour.md        Every screen, with what it does and why
    ├── 02-architecture.md        System diagram, code map, data flow, sync, routines
    ├── 03-agents-and-the-scout.md  Agents, tools, retrieval, the Scout pipeline, evals
    ├── 04-security.md            Threat model, the 31 layers, how they are tested
    ├── 05-design-system.md       Tokens, type, elevation, motion, the rules
    ├── 06-engineering.md         Stack, testing, CI, working with coding agents, build log
    ├── 07-desktop-and-web.md     Electron hardening, signing, updates, the edge lock
    └── decisions/                12 architecture decision records
```

<br/>

## Status

KaziScript is in daily internal use. Shipped: local models with per-job routing, desk and custom agents, group chats, the Scout, routines, the memory vault, projects, the Library, coding threads, cloud models (opt-in), the signed Mac app and the locked hosted site.

Next: tools for the email and back-office desks, a sports-scouting rubric, retrieval across all saved chats, the Scout's five-day duel, on-device fine-tuning (MLX) from the labelled decisions, and Windows code signing.

<br/>

<div align="center">

**Built by [shahzada-shah](https://github.com/shahzada-shah)**

<!-- Add your links here, for example:
[Portfolio](https://example.com) · [LinkedIn](https://www.linkedin.com/in/your-handle) · [Email](mailto:you@example.com)
-->

<sub>KaziScript and the KAZI mark are the author's. The demo uses invented sample subjects.</sub>

</div>
