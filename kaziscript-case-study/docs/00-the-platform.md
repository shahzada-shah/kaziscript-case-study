# The platform

[← Back to README](../README.md)

KaziScript started on a newsroom desk, but newsroom work is not what it is built from. It is built from general parts: **agents with rules, tools that are fenced, routines that run on a schedule, a memory you can read, a person who approves, and a model layer that runs from your own hardware up to the best cloud models.** The newsroom is the first deployment. Any work that follows the same pattern (gather, judge, draft, check, ask, learn) fits on the same parts.

- [One engine, many desks](#one-engine-many-desks)
- [From your hardware to the cloud, in one workspace](#from-your-hardware-to-the-cloud-in-one-workspace)
- [RAG and training data: a loop that learns](#rag-and-training-data-a-loop-that-learns)
- [What is shipped and what is next](#what-is-shipped-and-what-is-next)

---

## One engine, many desks

Every workflow below is put together from the same parts. Only the agent's rules, its tools and its knowledge change.

| Building block | What it gives any workflow |
|---|---|
| **Agents** | A role with rules, a model, a creativity level, tools and knowledge. You can write one by hand, or have a local model draft it from one line |
| **Tools** | Fetch, search, read a page, confirm a source, query a data source. Run by the app, fenced, read-only by default |
| **Routines** | An agent, a prompt and a schedule. They run on time, even with the app closed |
| **Pipelines** | Staged runs where the model judges and code does the bookkeeping: gather → sort → check → write → verify → guard |
| **Approvals** | "Needs you" cards that stop an agent and ask, plus Send, Hold and Reject on every result |
| **Memory** | Retrieval over your own documents, a vault of rules you can edit, and skills that switch on when they fit |
| **Learning** | Every decision you make becomes a labelled example, and changes are proven against an eval before they go live |
| **Models** | Local, cloud or both, chosen per job |

### Where it goes next

| Desk | How it maps | Status |
|---|---|---|
| **News scouting and drafting** | Feeds and pages → staged Scout → picks with Send, Hold and Reject → house-style drafts → fact check | **Live, in daily use** |
| **Email** | A routine reads the inbox → sorts by urgency and topic → drafts replies in your voice, with your past replies as retrieval → you approve every send | Same parts. Needs a mail tool |
| **Sports scouting** | Match reports, stats feeds and highlight videos → score prospects against a rubric → flag who to watch → a weekly report | Same pipeline as the news Scout, with a different rubric and feeds |
| **Manual and back-office tasks** | Checklists, data entry, reconciliations and weekly reports → a routine does the run → code checks the output → a person signs off | Same parts: routines, the code guard, approvals |
| **Code** | A bug → a private worktree → edits → checks in a sandbox → a pull request | **Live**, PR-only |
| **Research** | A question → search, open and confirm the sources → a cited brief → follow-ups | **Live** for any agent with web tools |

The point of the newsroom version was to prove the hard parts on real, daily work: unattended runs, untrusted web input, people approving results, and measuring quality instead of guessing at it. Those parts are the same for an inbox or a scouting department.

## From your hardware to the cloud, in one workspace

Most AI tools make you choose between private and local, or powerful and in the cloud. KaziScript runs both side by side, **per job**:

```mermaid
flowchart LR
  ask["A job"] --> router{"Which model?"}
  router -->|"private, routine, bulk"| local["Local models on your hardware<br/>Ollama · LM Studio"]
  router -->|"hardest reasoning, long context"| cloud["Cloud models<br/>Claude · OpenAI · Gemini"]
  local --> same["Same agents, tools, memory,<br/>approvals and history"]
  cloud --> same
```

- **Local by default.** Models run on your own machine, one job each: quick answers, code, agents and long jobs, reading images, and embeddings. **Auto** picks per message. Nothing leaves the computer, and nothing is charged per call.
- **Cloud when it earns it.** Claude, OpenAI and Gemini plug into the same model menu, with their premium features. On Claude, for example, replies stream with adaptive extended thinking, and the thinking is shown summarized beside the answer. The person switches cloud on per job and per model.
- **Mixed, not either-or.** A chat can move between a local and a cloud model. An agent can run local for its bulk work while a person sends the hard question to a frontier model, with the same tools, memory and history either way. Speed and cost are visible for both.
- **Guardrails that come with it.** Keys stay in the operating system's Keychain, and there is a monthly spend cap per provider. Jobs that must stay private (unattended routines, the memory pass, training data) are kept local in code, not just in settings ([ADR 0006](decisions/0006-cloud-models-opt-in-per-job.md)).
- **Your hardware, your choice.** The same app runs on a laptop with one small model or a workstation with several large ones. First run sizes the suggestions to the machine's memory.

## RAG and training data: a loop that learns

Retrieval makes an agent knowledgeable on day one. Training data makes it better on day thirty. KaziScript has both, connected:

```mermaid
flowchart LR
  run["Run<br/>a routine fires an agent"] --> check["Check<br/>code verifies the output"]
  check --> review["Review<br/>you keep, hold or fix"]
  review --> learn["Learn<br/>memory proposes rules and skill updates"]
  learn --> prove["Prove<br/>the eval scores with and without"]
  prove -->|"only if it helps"| run
```

- **Retrieval (RAG).** Hybrid BM25 + vector search over your own documents (house rules, guides, playbooks), embedded on-device and searched in the app. Agents get the passages that fit each message, fenced as material rather than orders.
- **Decision memory.** Every Send, Hold and Reject is stored. Settled cases skip the model entirely, and the closest past decisions go into the next run as worked examples.
- **Skills.** Markdown notes saying when to use a skill, its steps and how to check the result. They switch on per agent and can be edited in Obsidian or any editor.
- **The gate.** Overnight, the memory pass proposes new rules and draft skill updates. **A draft that doesn't raise the eval score is never switched on.** Without that gate, "self-improving" only means the prompt keeps growing.
- **Training data.** The labelled decisions, the eval set and seed examples are kept in a format ready for fine-tuning. The next step is fine-tuning a local model on them with MLX, on the same machine, so the data never leaves it.

## What is shipped and what is next

| Shipped | Next |
|---|---|
| Local models with per-job routing and Auto | Mail, calendar and sheets tools for the email and back-office desks |
| Cloud models (Claude, OpenAI, Gemini), per job, with caps | Rubrics and feeds for a sports-scouting desk |
| Agents, custom agents, group chats, projects | Retrieval across all saved chats, not just documents |
| Fenced web tools, read-only data sources | On-device fine-tuning (MLX) from the training data |
| The staged Scout, its eval set and the duel | Windows code signing |
| Routines, Dreaming, the vault, skills, the learning gate | |
| Coding threads (PR-only), the signed Mac app, the locked site | |
