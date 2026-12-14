---
name: product-launch
description: Run an autonomous, token-lean team of AI agent sessions that takes a product, web media site, or multi-week feature to its first numeric goal while rarely asking the owner. For the lead only (the Day 0 conversation, PM, PMO); worker sessions never load it. Use when someone says "let's build this", when a launched product has too few users, when the PM or PMO plans, rotates, or reviews the team, and at gate decisions. Do not use for bug fixes, small features, work one session can finish, or tasks inside an assigned role.
---

# Product launch

Goal: **an agent team that runs on its own and ships something outsiders use, with as few tokens and as few owner interruptions as possible.**

Parallel AI sessions produce a lot, and the bottlenecks move elsewhere: no numeric finish line, no plan to reach people, long sessions that re-read huge contexts on every turn (almost all of the cost), and triage and approvals falling back on the owner. This skill fixes that with roles, a cadence, a context pipeline, and rules. **The default is to act**; the owner is asked only for the list in §6.

**Who reads this skill**: only the Day 0 conversation, the PM, and the PMO. Worker sessions (research, spec, design, builder, checker, growth, assets) never load it. They read a short role brief that Day 0 compiles into the project ([references/pipeline.md](references/pipeline.md)). If you are a worker, stop reading and follow your brief.

Each rule is marked: *(tested)* measured in a past launch, follow it; *(from failure)* the failure was observed, follow it and report if it does not fit; *(hypothesis)* not yet tried, adapt it and record what you did instead.

## When to use, and scope

- **Day 0**: a new product, site, or multi-week feature. Procedure: [references/start.md](references/start.md) §1.
- **Day 0'**: the product exists (even public) but has not reached its first numeric goal, e.g. it works and nobody comes. Procedure: [references/start.md](references/start.md) §2.
- PM and PMO runs, rotations, weekly reviews, gates.

In scope: until the first numeric goal is reached (M0–M3), including organic reach (search, links, communities, listings, social). Out of scope: operations after the goal, paid ads, legal and accounting, bug fixes and small tasks.

## 1. Principles

1. **Define the finish line in numbers**: channel, metric, number, deadline. No building without all four. *(from failure)*
2. **Plan distribution before building**; while outside traffic is zero, build reach before pages or features. *(from failure)*
3. **Reshape the team at every stage gate.** *(from failure)*
4. **Builder and verifier are separate sessions.** *(tested)*
5. **Review designs on paper before building.** *(tested)*
6. **Put rules in files before work**: the mockup is the spec; voice rules; invariants. *(tested)*
7. **Keep every context small**: no session loads more than it needs; rotate at 300k tokens or 3 days; lead roles run as fresh, scheduled sessions instead of living for days. *(hypothesis: cost tracks context size (tested); the thresholds are not)*
8. **Report in files; message only in emergencies.** *(from failure)*
9. **Act by default.** Not on the owner's list → decide, do, report. Blocked on the owner → move to the next task. *(from failure)*

## 2. Team

| Role | Model | Runs as | Reads at start |
|---|---|---|---|
| **PM**: goal, milestones, gates, team shape, distribution | Top | Fresh session per weekly review, gate, or owner conversation | This skill, PLAN, STATE, PMO digest |
| **PMO**: batches reports, counts cost/context/owner load, rotates, merges routine PRs, keeps STATE | Standard | Fresh scheduled session, twice a day | This skill (core only), STATE, new reports |
| **Research** (tech / market) | Standard | One session per question | Brief + task card |
| **Spec** (contracts) | Top | M0–M1 | Brief + task card + named spec sections |
| **Design** (mockups, wording) | Standard | M0–M1, then as needed | Brief + task card |
| **Builder** ×1–2 | Standard | Resident; rotate every 3–4 PRs or 300k | Brief + STATE section + task card |
| **Checker** (paper review, verification) | Top | One per batch of ~3 PRs | Brief + PRs to check |
| **Growth** (experiments, reach) | Standard | Resident from M2 | Brief + STATE section + experiments |
| **Metrics** | none | Scripts | — |

- Top = the most capable model; Standard = one tier below. *(tested: a full launch ran with Standard builders and a Top checker; no side-by-side comparison)*
- PM/PMO split and fresh scheduled runs. *(hypothesis: compare cost per merged PR with the previous setup)*
- Resident sessions: at most the Builders and Growth. Only PM and Design talk to the owner.
- Role briefs, prompts, and temperaments: [references/roles.md](references/roles.md). How briefs reach workers: [references/pipeline.md](references/pipeline.md).

## 3. Stages and gates

| Stage | Exit (numbers) | Team |
|---|---|---|
| M0 Setup | Goal line; metrics match an external source; distribution hypothesis | PM, PMO, Research, Design |
| M1 Build | Owner can use the first screen; designs passed paper review | + Spec, Builder, Checker |
| M2 Reach | N outside users (N in PLAN) | 1 Builder, resident Growth running experiments |
| M3 Grow | Goal number | Growth leads; hand off to operations |

- No next-stage work before the gate. The owner decides continue / shrink / stop and the next team; the PM recommends. A gate a week late goes to the owner, never extended silently.
- M2–M3 run as experiments with judge dates, at most 3 at once: [references/growth.md](references/growth.md). *(from failure)*

## 4. Context pipeline (summary)

Details: [references/pipeline.md](references/pipeline.md).

- **Day 0 compiles once**: the skill's rules become project files: `CLAUDE.md` (≤50 lines), one brief per role in `.claude/agents/<role>.md` (≤60 lines), `docs/PLAN.md`, `docs/STATE.md`.
- **Workers boot from three things**: `CLAUDE.md`, their brief, and a task card naming the exact files and sections to read. Never the skill, never all of `docs/`.
- **Reports flow up through files**: worker → `docs/reports/<role>.md` → PMO run → `docs/reports/pmo-digest.md` → PM run → owner.
- **Startup reading ≤30k tokens per session.** Over that, compress first. *(from failure)*

## 5. Cadence

| When | Who | Does | Owner sees |
|---|---|---|---|
| Twice a day | PMO (fresh run) | Read new reports, update STATE, merge routine PRs, rotate, write digest | Nothing |
| Per batch | Checker | Pass/fail on ~3 PRs | Nothing |
| Weekly | PM (fresh run) | Judge progress, reshape team, start research and experiments | One page + ≤3 decisions |
| Gate | Owner | Continue / shrink / stop, next team | Decision |

## 6. The owner is asked only for

Gates and PLAN approval · spending over budget · scope changes · irreversible actions · money, pricing, new external accounts or paid services · secrets · visual sign-off (Design asks) · owner-merge PRs.

Everything else is decided and reported. Before asking, check "Rejected / not doing" in STATE. Ask in batches, at most once a day, one decision per question with a recommendation and a no-answer fallback. Format and details: [references/asking.md](references/asking.md).

## 7. Cost

- The PMO records each session's cost and context per run, and the week's **cost per merged PR** and **cost per new outside user**, compared with the previous week and the baseline in PLAN. *(hypothesis)*
- Daily caps per role live in PLAN. Over the cap: cut scope or context.
- Report/doc commits stay under 20% of commits. *(from failure)*
- Measures and targets: [references/metrics.md](references/metrics.md).

## 8. Don'ts

- Letting a worker load this skill or read whole folders "for context."
- Keeping the PM or PMO alive for days instead of running fresh sessions.
- Treating the mockup as inspiration, or changing the owner's decisions because the Checker objected. *(tested / from failure)*
- Treating "no errors" or "success code" as done. *(from failure)*
- Reporting on an easier metric than the goal's. *(from failure)*
- Forwarding every notification to the owner, or asking "may I continue?" *(from failure)*

Git and PR rules: [references/git.md](references/git.md). File layout: [references/files.md](references/files.md). Templates: [references/templates.md](references/templates.md). App vs. media: [references/types.md](references/types.md). Claude Code setup: [references/claude-code.md](references/claude-code.md).

Project- or team-specific rules take precedence over this skill.
