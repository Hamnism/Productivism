# Templates

## 1. Repository layout

Layout, owners, sizes, and naming: [files.md](files.md). If the project already has a place for decision records, use it.

## 2. docs/PLAN.md (launch plan)

```markdown
# Launch plan: 〈name〉
Approved: YYYY-MM-DD by owner

## Goal (one line)
〈metric〉 reaches 〈number〉 on 〈channel〉 by 〈deadline〉
e.g. Top 10 on Google for "〈target query〉", 30 outside visitors/day, within 30 days of start

## Starting point (Day 0' only)
Stage: M〈〉 · Baseline: 〈metric = value (source), measured YYYY-MM-DD〉

## For whom
〈1–2 lines on the first people who should use it〉

## Distribution hypothesis
The first 10 users come from 〈where〉 via 〈how〉. Measured by: 〈number〉

## Milestones
| | Exit (number) | Date | Team |
|---|---|---|---|
| M0 | Goal, metrics, distribution hypothesis | Day 1 | PM, PMO, 2 research, Design |
| M1 | Owner can use the first screen; reviewed | Day 〈〉 | + Spec, 〈n〉 Builders, Checker |
| M2 | 〈N〉 outside users | Day 〈〉 | 1 Builder, Growth |
| M3 | Goal number | Day 〈〉 | Growth-led, hand to periodic evaluation |

## Stop conditions
If M〈〉 slips by a week, decide continue / shrink / stop. 〈Numbers that mean stop〉

## Budget
Total up to $〈〉. Cost baseline: 〈previous setup's cost per merged PR or per day, or "none (new project)"〉. Daily cap per role: PM 〈〉, PMO 〈〉, Builder 〈〉, Growth 〈〉. Research: up to 〈〉 per task, at most 〈〉 at once. Growth experiments: up to $〈〉 each, at most 3 at once. Within these limits the team starts and stops work without asking.

## Not building
〈Outside prototype scope. Only the owner expands scope.〉
```

## 3. CLAUDE.md (read first by every session)

```markdown
# 〈name〉
## Invariants (5–8 lines)
- 〈safety, money, what must never leave the system〉
## Ownership
| Role | May write | Channels |
|---|---|---|
## Owner only
Merging owner-merge PRs / money, pricing, ads / new external accounts and new kinds of external posts / secrets / visual sign-off / expanding scope / gates
## Owner-merge paths
〈spec/, design/, CLAUDE.md, docs/PLAN.md, docs/decisions/, docs/strategy/voice.md, payments, auth, deploy config, destructive migrations, dependency manifests〉
Everything else: the PMO merges after the Checker passes it and CI is green.
## Flow
Decide (spec, mockup) → paper review → build → verify → PMO merges (owner merges owner-merge PRs) → test against the real thing
## Rules
- Never push onto a PR that passed or a branch that was merged
- The mockup is the spec; list every difference
- One section per file (no file touched by several PRs)
- Anywhere the UI says "done," decide from the response body
```

## 4. docs/STATE.md (current state)

```markdown
# Current state (updated YYYY-MM-DD HH:MM by PMO)
## Stage
M〈〉 · to exit: 〈remaining〉 · gate date: 〈〉
## KPI
| Metric | Yesterday | 7-day avg | Goal | Verdict |
## Roster
| Role | Session | Started | Context | Cost to date | Rotation due |
## Work in progress
| Task | Role | Status | Next |
## Waiting on owner
- 〈owner-merge PRs in order, decisions needed〉
## Rejected / not doing
- 〈item〉 — 〈reason〉 — owner: "〈short quote〉" (YYYY-MM-DD)
## Experiments
| ID | Hypothesis (channel, metric, target) | Judge date | Status |
## Owner load (this week)
Answers 〈n〉 · approvals 〈n〉 · merges 〈n〉 · prompts clicked 〈n〉
## Role sections (≤60 lines each)
### Builder
### Growth
…
```

## 5. Report formats

Role briefs and the worker boot prompt: [pipeline.md](pipeline.md) §2–§3.

**Child → `docs/reports/<role>.md` (append at each checkpoint)**
```
## YYYY-MM-DD HH:MM
Verdict: 〈OK / fix first / unverified〉
Did: 〈1 line〉  PR: #〈〉  Tests: 〈passed n / total m〉
Cost: $〈to date〉  Context: 〈k tokens〉
Next: 〈1 line〉
Decision needed: 〈none / what〉
```

**PMO → `docs/reports/pmo-digest.md` (overwritten each run, ≤30 lines)**
```
KPI: 〈table〉
Progress: 〈remaining〉 to M〈〉 exit
Blocked: 〈〉
Cost: 〈today per role; roles over cap〉
Rotations: 〈done / due〉
Startup sizes over budget: 〈session, tokens〉
Cost this week: 〈$〉 · per merged PR 〈$〉 · per new outside user 〈$〉
For the PM to decide: 〈〉
```

**PM → owner (weekly, one page)**
```
| KPI | Last week | 7-day avg | Goal | Verdict |
Milestone: M〈〉 on track / 〈n〉 days late (reason, 1 line)
Experiments: 〈started / adopted / stopped〉
Decided by the team this week: 〈rotations, team changes, merges (n), research〉
Owner load: 〈n〉 actions (last week 〈n〉)
Team changes: 〈〉
Cost: $〈〉 this week / budget $〈〉 · per merged PR $〈〉 (baseline $〈〉) · per new outside user $〈〉
Decisions needed (up to 3, with recommendation):
1. 〈〉 Recommended: 〈〉
Owner-merge PRs, in order: #〈〉 → #〈〉
```

## 6. Permissions

Permission categories: [asking.md](asking.md) §1. Claude Code example: [claude-code.md](claude-code.md).
