# File layout

## 1. Role IDs

Use the same ID in branch names, report file names, and labels. Lowercase. When two sessions of one role run at once, they still share the ID: each works on its own card and branch, and report entries are appended, so they do not collide.

| Role | ID |
|---|---|
| PM | `pm` |
| PMO | `pmo` |
| Tech / market research | `research` |
| Spec | `spec` |
| Design | `design` |
| Builder | `make` |
| Checker | `check` |
| Growth | `grow` |
| Assets | `asset` |

## 2. Repository layout

```
CLAUDE.md                         Principles every session reads first
docs/
  PLAN.md                         Launch plan
  STATE.md                        Current state (PMO)
  rejected.md                     "No" list: one line per item, append only
  reports/<role>.md               Reports per role (e.g. reports/make.md)
  reports/pmo-digest.md           PMO's summary for the PM (overwritten each run)
  reports/usage.md                Plan usage per scheduled run (written by a script)
  history/YYYY-MM-DD.md           History (one file per day)
  research/YYYY-MM-DD-<topic>.md  Research answers (one question per file)
  research/radar.md               Tech decisions (adopt / trial / watch / hold)
  experiments/E-YYYYMMDD-<topic>.md Growth experiments (one per file)
  decisions/D-YYYYMMDD-<topic>.md Decisions (one per file)
  strategy/voice.md               Voice rules
  strategy/channels.md            Channel-owner table
spec/                             Contracts between components (Spec)
design/                           Mockups, canonical wording, motion (Design)
src/ or apps/                     Product code (Builders; follow your stack's conventions)
tests/ or e2e/                    Checker's tests and probes
scripts/metrics/                  Metrics scripts
.claude/settings.json             Tool permissions
.claude/agents/<role>.md          Role briefs (≤60 lines), compiled at Day 0; used as session briefs and subagent definitions
```

Product-code folders follow the conventions of your language and framework. The shape of `docs/` follows this skill.

## 3. Rules per file

| File | Writer | Size | How | Read at startup | Changed via |
|---|---|---|---|---|---|
| `CLAUDE.md` | PM | ≤50 lines | Rewrite | Everyone | PR |
| `docs/PLAN.md` | PM | ≤100 lines | Rewrite (keep the approval date) | PM, PMO | PR (owner approves) |
| `docs/STATE.md` | PMO only | ≤150 lines | Rewrite every time | PM, PMO | Direct to main |
| `docs/rejected.md` | PM (owner's "no"), Growth (stopped experiments) | One line per item | Append only; never edit or delete; a reversal is a new line | Anyone before proposing or asking | Direct to main |
| `docs/reports/<role>.md` | That role only (research, growth, PM; roles with PRs report in the PR body) | ≤7 lines per entry | Append; PMO moves read entries to history and empties it | PMO | Direct to main |
| `docs/reports/pmo-digest.md` | PMO | ≤30 lines | Overwrite each run | PM | Direct to main |
| `.claude/agents/<role>.md` | Day 0, then PM at gates | ≤60 lines | Rewrite | That role only | PR |
| `docs/history/` | PMO | No limit | Append only | No (only when needed) | Direct to main |
| `docs/research/` | Research | One page | One question per file | No (PM passes the link) | Direct to main |
| `docs/experiments/` | Growth (or the experiment's owner) | One page | Written before starting; result appended on the judge date | Growth | Direct to main |
| `docs/decisions/` | PM | One page | One decision per file; never delete old ones, mark them superseded | No (summary in STATE) | Direct to main when it records an owner answer; PR otherwise |
| `docs/strategy/` | Growth | One page each | Rewrite | Growth | PR (owner confirms) |
| `spec/`, `design/` | Spec, Design | — | — | Builder, Checker (relevant parts only) | PR |
| Product code, tests | Builder, Checker | — | — | — | PR |

- **Records (STATE, reports, history, research, experiments) go straight to main.** Records must never add merges for the owner.
- **Rules and content (CLAUDE.md, PLAN, decisions, strategy, spec, design, code) go through PRs.**
- One writer per file, except `docs/rejected.md`, which is append-only. Only the PMO writes STATE; everyone else writes their own report. Records never conflict.

## 4. Naming

- Paths use lowercase letters, digits, and hyphens (e.g. `2026-03-02-payment-providers.md`). No spaces or non-ASCII characters.
- Dates are `YYYY-MM-DD`. Decision IDs are `D-YYYYMMDD-<topic>`.
- `<topic>` is 2–4 English words joined by hyphens and says what is inside (no `notes.md` or `misc.md`).
- When a file grows long, split it and link from the parent. One topic per file.

## 5. Keeping startup reading small

- Workers read `CLAUDE.md` + their brief + what the task card names. Never STATE. Budgets: worker ≤15k tokens, PMO ≤20k, PM ≤40k ([pipeline.md](pipeline.md) §1).
- **Joining an existing project (Day 0'):** startup reading can be far over the limit (one project's sessions started at 115k–160k tokens). Compressing it is the first task: cut CLAUDE.md to 50 lines, rewrite the handoff, operations, and decision documents into STATE (≤150 lines), put every past "no" into `docs/rejected.md`, and move the originals to `history/`. Decisions stay where they are, but STATE carries one line per decision that still applies.
- `docs/rejected.md` keeps one line per item, with the reason and a short quote of the owner's words. Agents check it before proposing or asking anything. Because it is append-only, a rewrite of STATE can never lose it.
- When STATE exceeds 150 lines, the PMO moves old sections to `history/`. Never mix history into "current state."
- For long documents (spec, design), the prompt names the sections to read. Never have a Builder read the whole thing.
