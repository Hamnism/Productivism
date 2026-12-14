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

## Reach test (M0, Day 0 only)
Public thing: 〈one page with one call to action / waitlist / hand-run trial〉, live by Day 3
Channels: 〈where it is posted; approving this plan approves these posts〉
Pass: ≥〈k〉 outside responses (signups, replies, clicks) by 〈date〉; team visits and bots excluded
Below k: change 〈audience or channel〉 and run once more, or stop

## Milestones
| | Exit (number) | Date | Team |
|---|---|---|---|
| M0 | Reach test passed; metrics agree with an external source | Day 〈〉 | PM, PMO, research, Design, 1 Builder card, Growth |
| M1 | Owner can use the first screen; reviewed | Day 〈〉 | + Spec, 〈n〉 Builders, Checker |
| M2 | 〈N〉 outside users | Day 〈〉 | 1 Builder, Growth |
| M3 | Goal number | Day 〈〉 | Growth-led, hand to periodic evaluation |

## Stop conditions
If M〈〉 slips by a week, decide continue / shrink / stop. 〈Numbers that mean stop〉

## Budget
Plan: 〈API / Pro / Max / Ultra〉. This project may use up to 〈n〉% of the plan's weekly limit (subscription) or $〈〉 in total (API). Profile: 〈standard / light〉 ([claude-code.md](claude-code.md) §Plans). Cost baseline: 〈previous setup's cost per merged PR or per day, or "none (new project)"〉. Daily cap per role: PM 〈〉, PMO 〈〉, Builder 〈〉, Growth 〈〉. Research: up to 〈〉 per task, at most 〈〉 at once. Growth experiments: up to $〈〉 each, at most 3 at once. Owner's time for posting from their own accounts: 〈n〉 minutes a week. Within these limits the team starts and stops work without asking.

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
〈spec/, design/, CLAUDE.md, docs/PLAN.md, docs/decisions/, docs/strategy/voice.md, .claude/, .github/, scripts/metrics/, payments, auth, deploy config, destructive migrations〉
Everything else, including free dependencies that pass the license check: the PMO merges after the Checker passes it and CI is green.
〈If the agents push with the owner's GitHub account: "Owner-merge is a rule, not enforced by GitHub."〉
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
Last PMO run: 〈commit SHA〉
## Work in progress
| Card (issue) | Role | Session started | Status | PR |
## Cost
| Role | Today | This week | Cap |
## Decisions in force (one line each; details in docs/decisions/)
- 〈〉
## Experiments
| ID | Hypothesis (channel, metric, target) | Judge date | Status |
## Owner load (this week)
Desk comments 〈n〉 · merges 〈n〉 · prompts clicked 〈n〉
## Plan usage
7-day: 〈n〉% (resets 〈date〉) · 5-hour: 〈n〉% · pace: 〈on track / ahead → slowed down〉
```

Waiting-on-owner items live on the owner desk issue, and the "no" list lives in `docs/rejected.md`, so the PMO's rewrite of STATE cannot lose them.

## 4b. docs/rejected.md (append only)

```markdown
# Rejected / not doing
- YYYY-MM-DD 〈item〉 — 〈reason〉 — owner: "〈short quote〉"
- YYYY-MM-DD 〈experiment E-…〉 stopped — 〈number vs target〉
- YYYY-MM-DD reversed: 〈item〉 — 〈new evidence〉 — owner: "〈quote〉"
```

## 5. Report formats

Role briefs, the worker boot prompt, and the task-card format: [pipeline.md](pipeline.md) §2–§4.

**Worker report: in the PR body under `## Report` (roles without a PR: append to `docs/reports/<role>.md`)**
```
## YYYY-MM-DD HH:MM
Verdict: 〈OK / fix first / unverified〉
Did: 〈1 line〉  PR: #〈〉  Tests: 〈passed n / total m〉
Cost: 〈$ or n/a〉  Context: 〈k tokens or n/a〉  (never guess)
Next: 〈1 line〉
Decision needed: 〈none / what〉
```

**PMO → `docs/reports/pmo-digest.md` (overwritten each run, ≤30 lines)**
```
KPI: 〈table〉
Progress: 〈remaining〉 to M〈〉 exit
Blocked: 〈〉
Cost: 〈today per role; roles over cap〉
Cards: 〈started / done / queued〉 · Queue covers 〈n〉 days
Owner desk: 〈new replies → PM run started / none〉
Startup sizes over budget: 〈session, tokens〉
Cost this week: 〈$〉 · per merged PR 〈$〉 · per new outside user 〈$〉
For the PM to decide: 〈〉
```

**PM → owner desk issue (weekly, one comment)**
```
| KPI | Last week | 7-day avg | Goal | Verdict |
Days since start: 〈n〉 · outside users so far: 〈n〉 (first 10 reached on day 〈n〉 / not yet)
Milestone: M〈〉 on track / 〈n〉 days late (reason, 1 line)
Experiments: 〈started / adopted / stopped〉
Decided by the team this week: 〈team changes, merges (n), research, experiments〉
Owner load: 〈n〉 actions (last week 〈n〉)
Team changes: 〈〉
Cost: $〈〉 this week / budget $〈〉 · per merged PR $〈〉 (baseline $〈〉) · per new outside user $〈〉
Decisions needed (up to 3, format in asking.md §5; answer like "1a 2b"):
[1] 〈〉 a) 〈recommended〉 b) 〈〉
Owner-merge PRs, in order: #〈〉 → #〈〉
```

## 6. Permissions

Permission categories: [asking.md](asking.md) §1. Claude Code example: [claude-code.md](claude-code.md).
