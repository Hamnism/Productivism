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
Total up to $〈〉. Daily cap per role: PM 〈〉, PMO 〈〉, Builder 〈〉. Research: up to 〈〉 per task, at most 〈〉 at once (the range the PM may start without asking).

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
Merges / money, pricing, ads / publishing and new kinds of external posts / secrets / visual sign-off / expanding scope
## Flow
Decide (spec, mockup) → paper review → build → verify → owner merges → test against the real thing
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
- 〈merge order, decisions needed〉
## Role sections (≤60 lines each)
### Builder
### Growth
…
```

## 5. Report formats

**Child → `docs/reports/<role>.md` (append at each checkpoint)**
```
## YYYY-MM-DD HH:MM
Verdict: 〈OK / fix first / unverified〉
Did: 〈1 line〉  PR: #〈〉  Tests: 〈passed n / total m〉
Cost: $〈to date〉  Context: 〈k tokens〉
Next: 〈1 line〉
Decision needed: 〈none / what〉
```

**PMO → PM (twice a day, ≤30 lines)**
```
KPI: 〈table〉
Progress: 〈remaining〉 to M〈〉 exit
Blocked: 〈〉
Cost: 〈today per role; roles over cap〉
Rotations: 〈done / due〉
For the PM to decide: 〈〉
```

**PM → owner (weekly, one page)**
```
| KPI | Last week | 7-day avg | Goal | Verdict |
Milestone: M〈〉 on track / 〈n〉 days late (reason, 1 line)
Team changes: 〈〉
Cost: $〈〉 this week / budget $〈〉
Decisions needed (up to 3, with recommendation):
1. 〈〉 Recommended: 〈〉
Merge order: #〈〉 → #〈〉
```

## 6. Permissions

Permission categories: [asking.md](asking.md) §1. Claude Code example: [claude-code.md](claude-code.md).
