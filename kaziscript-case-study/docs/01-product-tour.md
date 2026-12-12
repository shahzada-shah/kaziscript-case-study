# Product tour

[← Back to README](../README.md)

KaziScript is an agent workspace: chats, projects, agents, routines, memory and code, on local models with cloud models mixed in per job. Its first deployment is a newsroom, so the demo uses newsroom work. The same screens drive any desk ([The platform](00-the-platform.md)). This page walks through them and says why each one works the way it does.

- [The self-playing demo](#the-self-playing-demo)
- [1. Ask](#1-ask)
- [2. Scout](#2-scout)
- [3. Agents at work](#3-agents-at-work)
- [4. Group chat](#4-group-chat)
- [5. Routines and the morning review](#5-routines-and-the-morning-review)
- [6. Code](#6-code)
- [First run](#first-run)
- [Everywhere else](#everywhere-else)

---

## The self-playing demo

![The showcase page](../assets/showcase.jpg)

`/showcase` is a scripted run of the real interface for visitors who have no account, such as recruiters and sponsors. It is open before sign-in on the hosted site, and a short trailer of it plays under the sign-in button on the welcome screen.

- **No input, no model, no data.** The demo uses the app's own components with invented sample subjects (a "Harbor Lights" festival, "Lantern Records"). Nothing is sent anywhere.
- **A pretend pointer** moves between elements tagged `data-aim`, hovers them and clicks them, so menus, toggles and toasts behave as they do for a person.
- **Every frame is a pure function of time.** Timings live in one file and are unit tested, so a chapter looks the same on every screen and every run ([ADR 0012](decisions/0012-demo-as-a-pure-function-of-time.md)).
- **Kept out of the locked bundle.** The demo's code chunk is on the edge lock's allow list and imports no stores, agents or guidebook, so it can be public without exposing the app.

---

## 1. Ask

![Ask](../assets/tour/1-ask.jpg)

A new chat. The model menu lists each installed model with its job (quick answers, code, agents) and an effort level. **Auto** routes each message on its own: anything that looks like code goes to the code model, and everything else to the quick one.

The reply shows its working ("Worked for 1.6 s · 3 steps"), then the model, tokens per second and "on this computer". Bookmarking it raises a toast with **Undo**, which is how every reversible action in the app works ([ADR 0009](decisions/0009-undo-over-confirm.md)).

**Why:** people need to see which model answered and that it ran locally. Trust comes from showing that, not from a privacy page.

---

## 2. Scout

![Scout](../assets/tour/2-scout.jpg)

The daily scout runs as a routine at 7:00 AM. A stage bar (Feeds → Sort → Pick → Links → Report) sits above a live run log that you can filter and set to follow. Numbered picks arrive on the right with their desk, a routing decision and signal bars for confidence.

**Why:** a scout run makes 20 to 80 tool calls over 10 to 15 minutes. A stage bar and a log make that time legible, and the picks are cards a person can act on: Send, Hold or Reject. Every click is saved as training signal. The pipeline behind it is in [Agents & the Scout](03-agents-and-the-scout.md#the-scout).

---

## 3. Agents at work

![Agents](../assets/tour/3-agents.jpg)

Six agents work in parallel, each in its own lane. The desk lead plans the morning, forks the work out, waits on the others (shown as a live `n/5` counter) and joins it back for the final edit. Each agent shows its model, a "Needs you" badge when it is blocked and its context use against a 200k window.

When Fact check finds a figure with no source, it stops and asks. The decision opens from its block, and the same question lands in the Inbox.

**Why:** it shows parallel work, hand-offs and the person's decisions in one view. A grid of progress bars can't show any of those. The lanes design was reworked after feedback that the first version felt cramped: labels now sit above each lane, so nothing overlaps on short screens.

---

## 4. Group chat

![Group chat](../assets/tour/4-group.jpg)

`⌘K` opens any chat. A group chat puts several agents in one conversation: the editor tightens the brief, the fact checker flags what it couldn't source and the search agent writes the headline and slug. They answer in turn, and `@` picks who answers next.

**Why:** real desk work moves between roles. Each agent gets the room to itself (its own rules and model) and sees the others' replies by name, so the roles stay distinct.

---

## 5. Routines and the morning review

![Routines](../assets/tour/5-routines.jpg)

Routines are an agent, a prompt and a schedule. They run through macOS `launchd`, so they fire even when the app is closed. The morning screen lists what ran overnight. The memory pass (Dreaming) suggests new house rules, which you keep or skip, and kept rules are written into a plain Markdown vault that opens in Obsidian.

**Why:** an assistant that forgets every correction repeats the same mistakes. A memory you can read, edit and veto is safer than one that changes on its own.

---

## 6. Code

![Code](../assets/tour/6-code.jpg)

A coding thread fixes a bug in a private git worktree. It shows the diff, runs the repo's own lint, type check, tests and build in the macOS sandbox, then pushes a `kazi/*` branch and opens a pull request. It never pushes to main ([ADR 0007](decisions/0007-agents-never-push-to-main.md)).

**Why:** local models are good enough to fix small bugs, but not good enough to trust without review. The pull request is that review.

---

## First run

![First-run model setup](../assets/first-run-setup.jpg)

KaziScript ships with no models. Setup has three steps: install Ollama, choose the models folder and download models suggested for this computer's memory. **Find my models** looks for models the person already has, after one Allow. Nobody gets into the workspace until a local model answers.

---

## Everywhere else

<table>
<tr>
<td width="62%"><img src="../assets/command-palette.jpg" alt="Command palette" /><br/><b>Command palette.</b> <code>⌘K</code> searches chats, actions and prompts, with a gliding highlight and key hints. The app is keyboard first: <code>⌘E</code> refines a rough ask into a structured prompt, <code>⌘I</code> opens the side panel and <code>⌘/</code> lists every shortcut.</td>
<td width="38%"><img src="../assets/phone.jpg" alt="Phone layout" /><br/><b>Phone.</b> The showcase and the app adapt down to phone width.</td>
</tr>
</table>

Also in the product, not pictured: projects (a goal, instructions and files for every chat in them), artifacts with versions, a Library of every link and file from your chats, saved answers, a prompt library, an interface size setting (Compact, Regular, Large), and a status strip that shows which models are loaded and how fast they run.
