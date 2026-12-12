<div align="center">

<img src="docs/readme/logo.svg" width="76" alt="KaziScript" />

# KaziScript

### An AI agent workspace that runs from your own hardware up to the best cloud models.

Agents that scout, draft, check, ask before they act and learn from every decision.<br/>
Local models by default, with Claude, OpenAI and Gemini mixed in per job.<br/>
First deployed on a live newsroom desk, and built for email, scouting and the manual work in between.

<br/>

![React 19](https://img.shields.io/badge/React-19-0e0e10?style=for-the-badge&logo=react&logoColor=ececed)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-0e0e10?style=for-the-badge&logo=typescript&logoColor=ececed)
![Electron](https://img.shields.io/badge/Electron-45-0e0e10?style=for-the-badge&logo=electron&logoColor=ececed)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers-0e0e10?style=for-the-badge&logo=cloudflare&logoColor=ececed)
![Ollama](https://img.shields.io/badge/Ollama-local-0e0e10?style=for-the-badge&logo=ollama&logoColor=ececed)
![Tests](https://img.shields.io/badge/tests-399_passing-0e0e10?style=for-the-badge)

<br/>

### [▶&nbsp; Watch the live demo](https://kaziscript.com/showcase)

<sub>It plays by itself in the browser, with no sign-in. One minute, six chapters.</sub>

<br/>

<a href="https://kaziscript.com/showcase"><img src="docs/readme/agent-lanes.gif" width="100%" alt="Six agents working in parallel lanes: the desk lead hands out the morning's work, Fact check stops to ask a person, and the work joins back for the final edit." /></a>

<sub>Six agents at work. The lead forks the morning's work, Fact check stops to ask a person, and the work joins back for the final edit. <a href="docs/readme/agent-lanes.mp4">Watch it as video</a>.</sub>

<br/><br/>

[Why](#why-it-exists) · [Desks](#one-engine-many-desks) · [Tour](#the-tour) · [Local to cloud](#from-your-hardware-to-the-cloud) · [RAG and learning](#rag-and-a-loop-that-learns) · [Architecture](#architecture) · [Security](#security) · [Engineering](#how-it-was-built) · [Decisions](#key-decisions) · [Go deeper](#go-deeper)

</div>

<br/>

> [!NOTE]
> This is the **case study** for KaziScript. The product's source lives in a private repository. This repo shows what was built, how it fits together and why, with real numbers from the codebase. A walkthrough of the code is available on request.

<br/>

<table>
<tr>
<td align="center" width="25%"><h2>101</h2><sub>pull requests merged<br/>in eight days</sub></td>
<td align="center" width="25%"><h2>56k</h2><sub>lines of TypeScript,<br/>excluding vendored UI</sub></td>
<td align="center" width="25%"><h2>399</h2><sub>automated tests<br/>in 51 suites</sub></td>
<td align="center" width="25%"><h2>31</h2><sub>security layers,<br/>each one tested</sub></td>
</tr>
<tr>
<td align="center"><h2>3</h2><sub>surfaces: browser,<br/>desktop app, hosted site</sub></td>
<td align="center"><h2>5 + 3</h2><sub>local model jobs, plus Claude,<br/>OpenAI and Gemini per job</sub></td>
<td align="center"><h2>151</h2><sub>in-house icons,<br/>zero icon libraries</sub></td>
<td align="center"><h2>0</h2><sub>chats sent to a cloud<br/>service by default</sub></td>
</tr>
</table>

<br/>

## Why it exists

Most AI tools make you pick a side. Hosted assistants are powerful, but your data, your costs and your workflow live in someone else's service, and every conversation starts from zero. Local models keep things private, but usually arrive as a bare chat box with no agents, no schedule, no memory and no way to get better.

**KaziScript is one workspace for both.**

<table>
<tr>
<td width="25%" valign="top"><b>From your hardware to the cloud</b><br/><sub>Local models run on your own machine by default, one job each. Claude, OpenAI and Gemini join per job, with their premium features, spend caps and keys in your Keychain.</sub></td>
<td width="25%" valign="top"><b>Agents that do the work</b><br/><sub>Routines run on a schedule, even with the app closed. Staged pipelines let the model judge while code does the bookkeeping, and agents stop and ask when they should.</sub></td>
<td width="25%" valign="top"><b>Knowledge that compounds</b><br/><sub>Retrieval over your own documents from day one. Every decision you make becomes labelled training data, and a change goes live only when an eval proves it helps.</sub></td>
<td width="25%" valign="top"><b>Safe by construction</b><br/><sub>The model never touches the internet directly. Agents open pull requests and never push to main. Nothing is published or sent without a person.</sub></td>
</tr>
</table>

<br/>

## One engine, many desks

The newsroom was the proving ground: unattended runs, untrusted web pages, people approving results and quality that is measured, not guessed. The same parts fit any work that goes **gather → judge → draft → check → ask → learn**.

| Desk | The same parts, pointed at | Status |
|:--|:--|:--|
| **Newsroom** | 39 feeds → staged Scout → picks you Send, Hold or Reject → house-style drafts → fact check | **Live, in daily use** |
| **Code** | A bug → private worktree → sandboxed checks → a pull request, never a push to main | **Live** |
| **Research** | A question → search, open and confirm sources → a cited brief | **Live** for any agent with web tools |
| **Email** | Inbox → sort by urgency → replies drafted in your voice from your past replies → you approve every send | Same parts, needs a mail tool |
| **Sports scouting** | Match reports, stats and highlights → score prospects against a rubric → watch list → weekly report | Same pipeline as the news Scout |
| **Back office** | Checklists, data entry, reconciliations → a routine runs them → code checks the output → a person signs off | Same parts |

How the parts generalize, in detail: [**The platform →**](docs/00-the-platform.md)

<br/>

## The tour

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/1-ask.jpg" alt="Ask" /><br/><b>Ask.</b> Pick a model and an effort level from the menu, and get a house-style brief written on this computer. The answer shows its steps, its model and its speed. Bookmark it, with Undo.</td>
<td width="50%" valign="top"><img src="docs/readme/2-scout.jpg" alt="Scout" /><br/><b>Scout.</b> A 7 AM routine reads the feeds, sorts and scores every lead, checks every link and files numbered picks, with a live stage bar and run log.</td>
</tr>
<tr>
<td valign="top"><img src="docs/readme/3-agents.jpg" alt="Agents" /><br/><b>Agents at work.</b> Six agents in parallel lanes, each with its own model and context window. When one is unsure, it stops and asks.</td>
<td valign="top"><img src="docs/readme/4-group.jpg" alt="Group chat" /><br/><b>Group chat.</b> The editor, the fact checker and the search agent answer in turn, each in its own role. <code>@</code> picks who answers next.</td>
</tr>
<tr>
<td valign="top"><img src="docs/readme/5-routines.jpg" alt="Routines" /><br/><b>Routines and memory.</b> Jobs run overnight through macOS launchd, even with the app closed. In the morning you keep or skip the rules the memory pass suggests, written to a Markdown vault.</td>
<td valign="top"><img src="docs/readme/6-code.jpg" alt="Code" /><br/><b>Code.</b> A coding thread fixes a bug in a private worktree, runs lint, types, tests and build in the macOS sandbox, then opens a pull request.</td>
</tr>
</table>

<table>
<tr>
<td width="40%" valign="top"><img src="docs/readme/first-run-setup.jpg" alt="First-run model setup" /><br/><sub><b>First run.</b> No models ship with the app. Setup installs Ollama, finds the models you already have and suggests sizes for your memory.</sub></td>
<td width="40%" valign="top"><img src="docs/readme/command-palette.jpg" alt="Command palette" /><br/><sub><b>Keyboard first.</b> <code>⌘K</code> for everything, <code>⌘E</code> refines a rough ask into a structured prompt and <code>⌘/</code> lists every shortcut.</sub></td>
<td width="20%" valign="top"><img src="docs/readme/phone.jpg" alt="Phone" /><br/><sub><b>Phone.</b> It adapts down to phone width.</sub></td>
</tr>
</table>

<br/>

## From your hardware to the cloud

Local and cloud models sit side by side in the same menu and are chosen **per job**, not as an all-or-nothing switch.

```mermaid
flowchart LR
  job["A job"] --> pick{"Which model?"}
  pick -->|"private · routine · bulk"| local["Local models on your hardware<br/>Ollama · LM Studio"]
  pick -->|"hardest reasoning · long context"| cloud["Cloud models<br/>Claude · OpenAI · Gemini"]
  local --> same["Same agents, tools, memory,<br/>approvals and history"]
  cloud --> same
```

<table>
<tr>
<td width="50%" valign="top">

**Local, one job each**

| Model | Job |
|:--|:--|
| `gemma4:12b` | Quick answers |
| `qwen3.8:27b` | Code and harder problems |
| `nemotron-3.5-lightning:30b` | Agents and long jobs |
| `glm-ocr` | Reading screenshots and scans |
| `qwen3-embedding:0.6b` | Retrieval |

**Auto** routes every message, sending code to the code model and everything else to the quick one. Speed is measured per model on each machine.

</td>
<td width="50%" valign="top">

**Cloud, when it earns it**

- Claude, OpenAI and Gemini, with their premium features. Claude replies stream with adaptive extended thinking.
- **Off by default**, switched on per job and per model.
- Keys stay in the macOS Keychain and are never sent back to the page.
- A monthly spend cap per provider, with unknown models priced high so the cap trips early.
- Jobs that must stay private (unattended routines, the memory pass, training data) are kept local **in code**, not just in settings.

</td>
</tr>
</table>

<br/>

## RAG and a loop that learns

Retrieval makes an agent knowledgeable on day one. The learning loop makes it better on day thirty, and **only when the numbers say so**.

```mermaid
flowchart LR
  run["Run<br/>a routine fires an agent"] --> check["Check<br/>code verifies the output"]
  check --> review["Review<br/>you keep, hold or fix"]
  review --> learn["Learn<br/>memory proposes rules and skills"]
  learn --> prove["Prove<br/>the eval scores with and without"]
  prove -->|"only if it helps"| run
```

- **Hybrid retrieval.** BM25 plus vectors over your own documents, embedded on-device and searched in the app. Passages are fenced in the prompt as material, not orders.
- **Decision memory.** Every Send, Hold and Reject is stored. Settled cases skip the model, and the closest past calls become worked examples.
- **Skills** are Markdown notes that say when to use the skill, its steps and how to check the result. You can edit them in Obsidian.
- **The gate.** The overnight memory pass proposes rule and skill updates, and **a draft that doesn't raise the eval score is never switched on**.
- **Measured.** The Scout has a labelled eval set (main metric: zero false "ready" calls) and a daily duel against the hosted chatbot it is meant to replace. The bar was set in advance: five live days matching or beating it.
- **Training data.** Labelled decisions are kept ready for on-device fine-tuning with MLX, next on the roadmap.

<br/>

## Architecture

There is no app server and no cloud database. The React app sits on a **small local server on your own computer**, which runs the same code as Vite plugins in the browser version and inside Electron in the desktop app. The hosted site is the same build behind a Cloudflare Worker.

```mermaid
flowchart LR
  subgraph device["Your computer"]
    direction LR
    ui["React 19 app<br/>browser or Electron"] --> stores["Zustand stores"]
    stores --> api["services/api.ts<br/>the only storage code"]
    stores --> llm["services/llm.ts<br/>the only model code"]
    api --> ls[("Browser storage")]
    llm --> local["Local server<br/>/llm /web /sync /routines /code /cloud"]
    local --> ollama["Ollama · LM Studio"]
    local --> folder[("~/.kaziscript")]
    local --> keychain["Keychain"]
    launchd["launchd"] -.-> local
  end
  local -- "read-only, public addresses only" --> web["Public web"]
  local -. "opt-in per job, capped" .-> cloud["Claude · OpenAI · Gemini"]
  site["kaziscript.com<br/>Worker + Durable Object"] -. "linked: origin + bearer" .-> local
```

- **Two boundaries hold the codebase together.** Storage goes only through `services/api.ts`, and model calls go only through `services/llm.ts`. Adding sync, the hosted site and cloud models later meant no rewrite of pages.
- **One app, two shells.** The browser version and the signed desktop app behave identically and stay in step through a three-way merge into a local folder. Counters only go up, and the Scout's data has daily snapshots.
- **Tools, not browsing.** The model asks for a tool, and the app runs it and hands back plain text. The fetcher accepts only public addresses, checked again inside the connection's own DNS lookup.

[Full architecture →](docs/02-architecture.md)

<br/>

## Security

Agents that read the open web, hold API keys and talk to local services need a written threat model. KaziScript has one, with **31 layers** and a test for each.

| Threat | What stops it |
|:--|:--|
| A website in your browser calls the local server, including through DNS rebinding | Loopback-only binding, a `Host` check, a launch secret in the desktop app, a local key cookie in the browser version, same-origin checks |
| A page the agent reads carries hidden instructions | Prompt fences, a URL fence (the model can open only addresses it was shown) and public-address-only fetching |
| Content in the app tries to run script or reach Node | Raw HTML off in Markdown, a strict CSP, a sandboxed renderer, a narrow preload bridge, exact-origin IPC checks |
| A tampered copy of the app | Electron fuses, ASAR integrity, a signed and notarized build, SHA-512 checked updates |
| A cloud bill or a key leak | Cloud off by default and on per job, Keychain storage, monthly caps |
| Guessing passwords on the hosted site | An edge lock with a build-generated allow list, and a Durable Object with progressive lockout |

The tests attack the **real** desktop server over HTTP, probe the running Electron app with 21 attacks, and fuzz the edge lock with **10,000 path spellings**. Reviews found real holes, including DNS rebinding, an `http://127.0.0.1@evil.example` navigation trick and IPv4 hidden inside IPv6 addresses. All of them are closed and stay covered by those tests. [Full security model →](docs/04-security.md)

<br/>

## How it was built

**101 merged pull requests in eight days**, from December 5 to 12, 2026. Each one was gated by lint, a strict type check, 399 tests and a production build in CI.

I designed the product, set the rules and reviewed every change. Much of the implementation was done with **AI coding agents** working the way a team works with a lead:

- **One rules file.** `AGENTS.md` holds the rules, commands and code map. Taste is turned into rules there ("colour is for status", "storage only through `api.ts`") so it doesn't depend on anyone's memory.
- **Small pull requests with one goal each**, with screenshots and a checklist covering both shells and both screen sizes.
- **Hard boundaries** that agents can't argue with: lint, strict types, two service boundaries and tests that fail loudly.
- **Agents never merge.** The product enforces the same rule for its own coding agents.
- **Production follows main.** Every merge updated the running desktop app automatically.

<table>
<tr>
<td width="50%" valign="top">

**Stack**

React 19 · TypeScript 5.9 (strict) · Vite 7 · Tailwind (tokens only) · Zustand 5 · React Router 7 · Electron 45 · Cloudflare Workers and Durable Objects · Ollama / LM Studio · Claude, OpenAI and Gemini APIs. **Ten runtime dependencies.**

</td>
<td width="50%" valign="top">

**Design system**

A monochrome palette where colour means status. Tokens only, with no raw hex. 151 in-house icons. A rem type scale that follows the interface-size setting. A motion kit with run states, gliding highlights and Undo toasts. No focus rings and no autofill, by spec. [Design system →](docs/05-design-system.md)

</td>
</tr>
</table>

<details>
<summary><b>Build log, day by day</b></summary>

<br/>

| Day | Shipped |
|:--|:--|
| Dec 5 | Redesign onto a token-based dark shell, local models only, the agents' rules file, a dependency audit down to zero |
| Dec 6 | 11 desk agents with guidebook retrieval, web tools, the Scout, the daily scout, the staged Scout with an eval scorecard |
| Dec 7 | Component library, read-only data sources (Sanity, Supabase), design-system pass, numbered and routed picks |
| Dec 8 | Custom agents, the Library, Dreaming (overnight memory), the Electron app with first-run setup, desktop hardening, the icon set, auto-sync |
| Dec 9 | Routines on launchd, group chats, the hosted site with the edge lock, PR-only coding threads, model auto-detect, the Scout duel |
| Dec 10 | Motion kit, Undo toasts everywhere, linking the site to your own computer |
| Dec 11 | Sync hardening with snapshots, cloud models (opt-in, Keychain, caps), the Scout on the hosted site |
| Dec 12 | The self-playing demo, the welcome trailer and the agent lanes |

</details>

<br/>

## Key decisions

| | Decision | Why, in one line |
|:--|:--|:--|
| [0001](docs/decisions/0001-local-models-first.md) | Local models by default | Private, free per call, works offline, so quality has to be earned with evals |
| [0002](docs/decisions/0002-no-app-server-two-boundaries.md) | No app server, two boundaries | Storage and models each change in one file |
| [0003](docs/decisions/0003-one-codebase-two-shells.md) | One codebase, two shells | The browser and desktop app can't drift apart |
| [0004](docs/decisions/0004-no-cloud-database.md) | No cloud database | No server-side data to breach, and you own your files |
| [0005](docs/decisions/0005-edge-lock-for-the-hosted-site.md) | Lock the site at the edge | A client-side sign-in would leave the code public |
| [0006](docs/decisions/0006-cloud-models-opt-in-per-job.md) | Cloud opt-in, per job, capped | No silent data leaving the machine, no surprise bills |
| [0007](docs/decisions/0007-agents-never-push-to-main.md) | Agents never push to main | Green checks don't mean a change is right |
| [0008](docs/decisions/0008-the-model-never-touches-the-internet.md) | The app runs the tools | Every request the model causes goes through code that can say no |
| [0009](docs/decisions/0009-undo-over-confirm.md) | Undo over "Are you sure?" | Fast by default, forgiving when it matters |
| [0010](docs/decisions/0010-in-house-icons-and-tokens.md) | In-house icons and tokens | Consistency by structure, not by memory |
| [0011](docs/decisions/0011-measure-the-scout.md) | Measure the Scout | The bar for switching over is set before the results |
| [0012](docs/decisions/0012-demo-as-a-pure-function-of-time.md) | The demo is a pure function of time | Always current, deterministic and safe to show anyone |

<br/>

## Status

In daily use. **Shipped:** local models with per-job routing, cloud models, desk and custom agents, group chats, the Scout and its evals, routines, memory and skills, projects, the Library, PR-only coding threads, the signed Mac app and the locked hosted site.

**Next:** tools for the email and back-office desks, a sports-scouting rubric, retrieval across all saved chats, on-device fine-tuning with MLX, and Windows code signing.

<br/>

## Go deeper

| | |
|:--|:--|
| [**The platform**](docs/00-the-platform.md) | One engine, many desks. Local to cloud. RAG and the learning loop |
| [**Product tour**](docs/01-product-tour.md) | Every screen, what it does and why |
| [**Architecture**](docs/02-architecture.md) | System diagram, code map, the life of a message, sync, routines, the hosted site |
| [**Agents and the Scout**](docs/03-agents-and-the-scout.md) | Models, agents, fenced tools, retrieval, the staged Scout, evals and the duel |
| [**Security**](docs/04-security.md) | The threat model, the 31 layers, how they are tested, bugs found and fixed |
| [**Design system**](docs/05-design-system.md) | Tokens, type, elevation, icons, motion and the rules |
| [**Engineering**](docs/06-engineering.md) | Stack, quality gates, testing strategy, working with coding agents |
| [**Desktop and web**](docs/07-desktop-and-web.md) | Electron hardening, signing and updates, the edge lock, linking the site |
| [**Decision records**](docs/decisions/README.md) | Twelve decisions, with the options weighed |

<br/>

<div align="center">

**Built by [shahzada-shah](https://github.com/shahzada-shah)**

<!-- Add your links here, for example:
[Portfolio](https://example.com) · [LinkedIn](https://www.linkedin.com/in/your-handle) · [Email](mailto:you@example.com)
-->

<sub>KaziScript and the KAZI mark are the author's. The demo uses invented sample subjects.</sub>

</div>
