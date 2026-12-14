---
name: product-launch
description: Run an autonomous, token-lean team of AI agent sessions that takes a product, web media site, or multi-week feature to its first numeric goal while rarely asking the owner. For the lead only (the Day 0 conversation, PM, PMO); worker sessions never load it. Use when someone says "let's build this", when a launched product has too few users, when the PM or PMO plans, staffs, or reviews the team, and at gate decisions. Do not use for bug fixes, small features, work one session can finish, or tasks inside an assigned role.
---

# Product launch

Goal: **an agent team that runs on its own and ships something outsiders use, with as few tokens and as few owner interruptions as possible.**

Parallel AI sessions produce a lot, and the bottlenecks move elsewhere: no numeric finish line, building before anyone has shown interest, long sessions that re-read huge contexts on every turn (almost all of the cost), and triage and approvals falling back on the owner. This skill fixes that with roles, a cadence, a context pipeline, and rules. **The default is to act**; the owner is asked only for the list in §6.

**Who reads this skill**: only the Day 0 / Day 0' conversation and the PM at a gate. Every other session, including the routine PM and PMO runs, boots from a short role brief that Day 0 compiles into the project ([references/pipeline.md](references/pipeline.md)). If you are a worker, stop reading and follow your brief.

Rules here are marked: *(tested)* measured in a past launch, follow it; *(from failure)* the failure was observed but the fix is not proven, follow it and report if it does not fit; *(hypothesis)* not yet tried, adapt it and record what you did instead. **Any unmarked number, here or in the references, is a hypothesis.**

## When to use, and scope

- **Day 0**: a new product, site, or multi-week feature. Procedure: [references/start.md](references/start.md) §1.
- **Day 0'**: the product exists (even public) but has not reached its first numeric goal, e.g. it works and nobody comes. Procedure: [references/start.md](references/start.md) §2.
- PM and PMO runs, weekly reviews, gates.

In scope: until the first numeric goal is reached (M0–M3), including organic reach (search, links, communities, listings, social). Out of scope: operations after the goal, paid ads, legal and accounting, bug fixes and small tasks.

## 1. Principles

1. **Define the finish line in numbers**: channel, metric, number, deadline. No building without all four. *(from failure)*
2. **Prove reach before building.** Put the smallest public thing in front of outside people within days, and spend nothing on M1 until they respond. *(from failure: two launches built first and got almost no outside users)*
3. **Reshape the team at every stage gate.** *(from failure)*
4. **Builder and verifier are separate sessions.** *(tested)*
5. **Review designs on paper before building.** *(tested)*
6. **Put rules in files before work**: the mockup is the spec *(tested)*; voice rules before the first post *(from failure)*; invariants in CLAUDE.md *(hypothesis)*.
7. **Keep every context small**: one task card per worker session, leads run as fresh scheduled sessions, nobody reads more than the job needs. *(cost tracks context size: tested; this way of keeping it small: hypothesis)*
8. **Report in files; message only in emergencies.** *(from failure)*
9. **Act by default.** Not on the owner's list → decide, do, report. *(from failure)*

## 2. Team

| Role | Model | Runs as | Reads at start |
|---|---|---|---|
| **PM**: goal, milestones, gates, backlog, team shape, distribution | Top | Fresh session per weekly review, gate, or owner reply | Its brief, PLAN, STATE, PMO digest, owner desk; this skill only at gates |
| **PMO**: batches reports, counts cost and owner load, starts cards, merges routine PRs, keeps STATE | Standard | Fresh scheduled session, twice a day | Its brief, STATE, new reports and PRs |
| **Research** (tech / market) | Standard | One session per question | Brief + task card |
| **Spec** (contracts) | Top | One session per contract section (M0–M1) | Brief + task card + named spec sections |
| **Design** (mockups, wording) | Standard | One session per screen | Brief + task card |
| **Builder** (≤2 at once) | Standard | One session per card = one PR | Brief + task card |
| **Checker** (paper review, verification) | Top | One session per batch of ~3 PRs | Brief + PRs to check |
| **Growth** (reach test, experiments) | Standard | Fresh scheduled session, daily, from M0 | Brief + due experiments |
| **Metrics** | none | Scripts | — |

- Top = the most capable model; Standard = one tier below. *(hypothesis: never compared side by side; check the current price ratio)* Which models and how many sessions at once depend on the owner's plan: [references/claude-code.md](references/claude-code.md) §Plans.
- **No resident sessions.** One card = one fresh session = one PR (or one answer). A session that reaches half its context window before finishing stops, reports, and the PMO splits the card. *(hypothesis: watch the Checker's first-pass rate for lost familiarity with the code)*
- PM/PMO split and fresh scheduled runs. *(hypothesis: compare cost per merged PR with the previous setup)*
- Only the PM and Design talk to the owner, and only on the owner desk issue ([references/asking.md](references/asking.md)).
- Role briefs, prompts, and temperaments: [references/roles.md](references/roles.md). How briefs and cards reach workers: [references/pipeline.md](references/pipeline.md).

## 3. Stages and gates

| Stage | Exit (numbers) | Team |
|---|---|---|
| M0 Reach test | Goal line; smallest public thing live within 3 days of plan approval; ≥k outside responses (k in PLAN); metrics agree with an external source in order of magnitude | PM, PMO, Research, Design, 1 Builder card, Growth |
| M1 Build | Owner can use the first screen; designs passed paper review | + Spec, Builders, Checker |
| M2 Reach | N outside users (N in PLAN) | 1 Builder, Growth running experiments |
| M3 Grow | Goal number | Growth leads; hand off to operations |

- **At every gate, research before planning**: before writing the next stage's cards, the PM starts one research task on the parts and tools that stage needs, for the product and for the team's own work. *(hypothesis)*
- M0 below k by its gate date: change the audience or channel and run it once more, or stop. Never go to M1 on hope. *(hypothesis)*
- No next-stage work before the gate. The owner decides continue / shrink / stop and the next team; the PM recommends. A gate a week late goes to the owner, never extended silently.
- Growth runs as experiments with judge dates. The format is *(from failure)*; "at most 3 at once" is a *(hypothesis)*: [references/growth.md](references/growth.md).

## 4. Context pipeline (summary)

Details: [references/pipeline.md](references/pipeline.md).

- **Day 0 compiles once**: the skill's rules become project files: `CLAUDE.md` (≤50 lines), one brief per role in `.claude/agents/<role>.md` (≤60 lines), `docs/PLAN.md`, `docs/STATE.md`, `docs/rejected.md`, and the first two weeks of task cards as issues.
- **Every routine session boots from a brief** (`--agent <role>`), which is far smaller than a default session: in one dry run, sessions started from a brief began at about 7k tokens, default sessions at about 28k before reading anything. *(observed once)*
- **Workers boot from three things**: `CLAUDE.md`, their brief, and a task card naming the exact files and sections to read. Never the skill, never STATE, never all of `docs/`.
- **Reports flow up through files**: worker → PR body ` → `docs/reports/pmo-digest.md` → PM run → owner desk issue.
- **Startup reading** (files read before the first action): worker ≤15k tokens, PMO ≤20k, PM ≤40k. Over that, compress first. *(hypothesis; the failure, 115k–160k in one project's sessions, was observed)*

## 5. Cadence

| When | Who | Does | Owner sees |
|---|---|---|---|
| Twice a day | PMO (fresh run) | Read new reports, update STATE, merge routine PRs, start ready cards, check the owner desk, write digest | Nothing |
| Daily | Growth (fresh run) | Act on running experiments; judge the ones due | Nothing |
| Per batch | Checker | Pass/fail on ~3 PRs | Nothing |
| Weekly | PM (fresh run) | Judge progress, top up the backlog, reshape team, start research | One comment on the owner desk + ≤3 decisions |
| Owner replies | PM (started by the next PMO run) | Record the answers, act on them | Nothing more |
| Gate | PM, then owner | Research the next stage's parts and tools; recommend; owner decides continue / shrink / stop and the next team | Decision |

## 6. The owner is asked only for

Gates and PLAN approval · spending over budget · scope changes · irreversible actions · money, pricing, new external accounts or paid services · secrets · visual sign-off (Design asks) · owner-merge PRs.

Everything else is decided and reported. Before asking, check `docs/rejected.md` and the decisions. Ask on the owner desk issue, in batches, at most once a day, numbered, with a recommendation and a no-answer fallback; the owner answers with a short comment ("1a 2b"). Details: [references/asking.md](references/asking.md).

## 7. Cost

- The PMO records each run's cost where the environment shows it, and the week's **cost per merged PR** and **cost per new outside user**, compared with the previous week and the baseline in PLAN. *(hypothesis)*
- Track **days to the first 10 outside users** from Day 0 (or Day 0').
- Daily caps per role live in PLAN. Over the cap: cut scope or context.
- **On a subscription plan, watch the plan's usage.** Every scheduled run records the plan's usage percentage; when the pace would hit the limit before it resets, the PMO slows the team down on its own, and the PM asks the owner before 80%. [references/claude-code.md](references/claude-code.md) §Plans. *(hypothesis)*
- Keep record commits under about 20% of all commits. *(hypothesis)*
- Measures and targets: [references/metrics.md](references/metrics.md).

## 8. Don'ts

- Letting a worker load this skill, read STATE, or read whole folders "for context."
- Keeping any session alive across tasks, or the PM or PMO alive for days.
- Building M1 before outside people respond to the reach test.
- Treating the mockup as inspiration *(tested)*, or changing the owner's decisions because the Checker objected.
- Treating "no errors" or "success code" as done. *(from failure)*
- Reporting on an easier metric than the goal's. *(from failure)*
- Forwarding every notification to the owner, or asking "may I continue?" *(from failure)*

Git and PR rules: [references/git.md](references/git.md). File layout: [references/files.md](references/files.md). Templates: [references/templates.md](references/templates.md). App vs. media: [references/types.md](references/types.md). Claude Code setup: [references/claude-code.md](references/claude-code.md).

Project- or team-specific rules take precedence over this skill.
