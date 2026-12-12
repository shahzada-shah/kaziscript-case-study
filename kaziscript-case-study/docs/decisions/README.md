# Architecture decision records

[← Back to README](../../README.md)

Each record gives the context, the decision, the options weighed and what it led to. They are short on purpose: the point is the reasoning, not the paperwork.

| # | Decision | Date |
|---|---|---|
| [0001](0001-local-models-first.md) | Run every model on the person's own computer by default | 2026-12-05 |
| [0002](0002-no-app-server-two-boundaries.md) | No app server, and exactly two boundaries: storage and models | 2026-12-05 |
| [0003](0003-one-codebase-two-shells.md) | One codebase for the browser and the desktop app, synced through a local folder | 2026-12-08 |
| [0004](0004-no-cloud-database.md) | No cloud database, even for multiple users | 2026-12-09 |
| [0005](0005-edge-lock-for-the-hosted-site.md) | Lock the hosted site at the edge, not in the app | 2026-12-09 |
| [0006](0006-cloud-models-opt-in-per-job.md) | Cloud models only by opt-in, per job, with keys in the Keychain and spend caps | 2026-12-11 |
| [0007](0007-agents-never-push-to-main.md) | Agents open pull requests and never push to main | 2026-12-09 |
| [0008](0008-the-model-never-touches-the-internet.md) | The model never touches the internet: the app runs its tools | 2026-12-06 |
| [0009](0009-undo-over-confirm.md) | Undo instead of "Are you sure?" | 2026-12-10 |
| [0010](0010-in-house-icons-and-tokens.md) | In-house icons and tokens, monochrome by default | 2026-12-07 |
| [0011](0011-measure-the-scout.md) | Measure the Scout before trusting it | 2026-12-06 |
| [0012](0012-demo-as-a-pure-function-of-time.md) | Build the demo as a pure function of time | 2026-12-11 |
