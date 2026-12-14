---
name: product-launch
description: How to take a new product, web media site, or multi-week feature from idea to its first numeric goal using multiple AI agent sessions. Covers the team (PM, PMO, research, spec, design, build, verify, growth), milestones and gates defined by numbers, the decision cadence, the Git and PR flow, when to ask the owner, and rules for rotating sessions and controlling cost. Use when someone says "let's build this", when starting or rotating agent sessions, at weekly reviews, and at gate decisions. Do not use for bug fixes, small features, work one session can finish, or steady-state improvements after launch.
---

# Product launch

Goal: **ship something outsiders actually use, with as few tokens and as little owner effort as possible.**

When you run several AI sessions in parallel, output grows fast. The bottlenecks show up elsewhere:

- Nobody defined the finish line, so the agents keep building.
- Nobody decided how the product reaches people, so nobody comes.
- The longer a session runs, the more the same task costs. Almost all of the cost is the context re-read on every turn, not the text written.
- Triage, catching up, and deciding the next move fall back on the owner (the human).

This skill prevents that with roles, a cadence, and rules.

## When to use

**Use**
- When starting a new product, web media site, or a feature that will take several weeks ("let's build this" = Day 0).
- When starting or rotating sessions, at weekly reviews, and at gate decisions.

**Do not use**
- For bug fixes, small features, or work one session finishes within 3 days. Setting up the team costs more than it saves.
- For steady-state improvements after launch (see Scope).

## Scope

**In scope**: from the idea to the first numeric goal (M0–M3). The distribution hypothesis and the mechanisms that bring in the first outside users are in scope, because deciding how to reach people before building is the core of this skill.

**Out of scope**
- Operations after the goal is reached: ongoing improvements, incident response, support, long-running measurement and evaluation.
- Full-scale promotion: paid ads, campaigns, long-term marketing.
- Legal, accounting, and pricing decisions (the owner decides).

At the M3 gate, hand the following to whoever runs operations: the PLAN results, STATE, the measurement setup, the channel-owner table, and the voice rules.

## 1. Principles

1. **Define the finish line in numbers.** The goal is one line with channel, metric, number, and deadline. If any of the four is missing, do not start building.
2. **Write the distribution plan before building.** Do not build without a hypothesis for where the first 10 users come from. While outside traffic is zero, build the mechanisms that reach people before adding pages or features.
3. **Reshape the team at every stage.** Building and distributing need different roles. Gates also decide which roles to remove.
4. **The builder and the verifier are separate sessions.** A builder's "all tests pass" is not reliable.
5. **Review on paper before building.** Having designs and mockups read before any code is written is the cheapest, most effective check.
6. **Put rules in files before work starts.** The mockup is the spec; voice rules; invariants. Rules that live only in chat cause the same correction to repeat across roles.
7. **Keep sessions short.** Rotate when the per-turn context exceeds 300k tokens or after 3 days, whichever comes first.
8. **Report in files; keep messages minimal.** Every message received makes the receiver re-read its entire context.

## 2. Team

Responsibilities, temperament, and prompts for each role: [references/roles.md](references/roles.md).

| Group | Role | Model | Lifetime |
|---|---|---|---|
| Steering | **PM**: goal, milestones, gate calls, team changes, distribution hypothesis | Top | Resident, rotate every 3 days |
| Steering | **PMO**: batch-reads reports, tracks progress/cost/context, runs rotations, keeps STATE | Standard | Resident, rotate every 3 days |
| Research | **Tech research** / **Market research** | Standard | One question per session, disposable |
| Decide | **Spec** (contracts between components) | Top | M0–M1 |
| Decide | **Design** (mockups, wording, motion) | Standard | M0–M1, then as needed |
| Build | **Builder** | Standard | 1–2 resident, rotate every 3–4 PRs |
| Verify | **Checker** (paper review before building, re-verification after) | Top | Disposable, one per batch |
| Grow | **Growth** (reach mechanisms, voice rules) | Standard | Hypothesis at M0, resident from M2 |
| — | **Metrics** | None | Automated scripts |
| — | **Assets** (images, video) | Standard | As needed, disposable |

- **Top** means the most capable model; **Standard** means one tier below. Put Top on judgment and on catching mistakes; Standard is enough for producing volume. At the same context size, Standard is much cheaper.
- PM and PMO are split so that heavy judgment (Top) and counting/batching (Standard) run on different models, which cuts cost.
- At most **4–5 resident sessions at once: PM, PMO, 1–2 Builders, and (from M2) 1 Growth.** Everything else is started per task and closed when done. Adding roles never lowers daily cost; parallel sessions simply add up.
- Only **PM and Design** talk to the owner directly. PMO never does.
- Each folder or channel has exactly one owning role. To change something you do not own, ask; do not edit.

## 3. Day 0 (the "let's build this" conversation)

The conversation where someone says "let's build this" is Day 0. The agent in that conversation does the following, in order.

1. **Ask the owner four things**: who it is for / the success number (channel, metric, number) / the deadline / the budget.
2. **Start two research tasks**: tech (building blocks, existing components) and market (competitors, pricing, acquisition channels). Continue with step 3 while they run.
3. **Write the launch plan** (`docs/PLAN.md`, template in [references/templates.md](references/templates.md)): the one-line goal, distribution hypothesis, M0–M3 exits and dates, team per stage, decision calendar, stop conditions, budget, and what not to build.
4. **Lay the foundation**: `CLAUDE.md` (invariants, ownership table, owner-only actions), `docs/STATE.md`, tool permissions, `.gitignore`, branch protection, labels, and M0–M3 milestones ([references/git.md](references/git.md) §1).
5. **Once the owner approves the plan**, start the PM and PMO sessions and hand over.

Differences by product type (app vs. media): [references/types.md](references/types.md). How to set this up in Claude Code: [references/claude-code.md](references/claude-code.md).

## 4. Stages and gates

| Stage | Exit (in numbers) | Active roles |
|---|---|---|
| M0 Setup (Day 0–1) | One-line goal written; metrics running and matching an external source in order of magnitude; distribution hypothesis written | PM, PMO, Research, Design |
| M1 Build | Owner can use the first screen; designs passed paper review | + Spec, Builder, Checker |
| M2 Reach | N outside people used it (N is in the plan) | Builders down to 1; Growth becomes resident; market research on channels |
| M3 Grow | Goal number reached | Growth leads; 1 Builder; move to periodic evaluation |

- **Do not start next-stage work before passing the gate.** At each gate the owner decides continue / shrink / stop and the next team. The PM brings a recommendation.
- If a gate date slips by a week, the PM must bring the gate decision to the owner. Never extend silently.

## 5. Decision cadence

| Cadence | Who | What | To the owner |
|---|---|---|---|
| Daily | Metrics (automated), PMO | Update the numbers. No decisions | Nothing |
| Per batch (~3 PRs) | Checker → PMO | Collect pass/fail; check whether rotation is due | "Ready to merge," with order |
| Weekly | PM | On track? Reshape the team? Start research? | One page, plus up to 3 decisions with recommendations |
| Gate | Owner (with PM's recommendation) | Continue / shrink / stop, next team | Decision |

## 6. Asking the owner

Details: [references/asking.md](references/asking.md).

- **Settle tool permissions (confirmation prompts) on Day 0, in configuration.** Assume the owner cannot click prompts in child sessions. A child stuck on a prompt is a configuration gap; the PMO fixes the configuration.
- **Sort decisions into four levels.**
  - Decide yourself: how to build within your own area.
  - Decide, then report (PM): rotations, team changes within the plan, build order, research within budget.
  - Ask first (PM asks): over-budget spend, scope changes, gates, new external services, irreversible actions, publishing policy.
  - Owner only: merges, money/pricing/ads, publishing, secrets, visual sign-off, expanding scope.
- When unsure, ask whether it can be undone. Reversible: decide, then report. Irreversible: ask first.
- **Ask immediately only when work is blocked and waiting makes things worse.** Otherwise queue it under "Waiting on owner" in STATE and ask in the weekly report or at a gate. Never ask "may I continue?" mid-task.
- **Only the PM asks** (Design for visuals). One decision per question, 2–4 options with a recommendation, self-contained wording, and the fallback if no answer comes.

## 7. When to start research

So the owner does not have to ask every time, the PM or PMO starts research on their own in these cases:

1. M0: one tech and one market task.
2. Before designing a new component: tech research before the Spec role starts.
3. When a Builder gets stuck on the same problem twice.
4. Entering M2: market research on acquisition channels.

Each answer is one file per question in `docs/research/`, one page long. Close the session when done. Procedure: the research section of roles.md.

## 8. Session rules

- **Rotation**: when per-turn context exceeds 300k tokens or after 3 days, whichever comes first. Builders also rotate every 3–4 PRs. Steps: the old session rewrites its section of STATE → the PMO starts the new one → the new one does one small task → stop the old session's schedules and close it → update the roster in STATE.
- **Startup reading**: `CLAUDE.md` (≤50 lines) + `docs/STATE.md` (≤200 lines, ≤60 lines per role section) + your own role section. 30k tokens total at most. History is appended to `docs/history/` and not read at startup. File layout, owners, sizes, and naming: [references/files.md](references/files.md).
- **Records go straight to main; rules and content go through PRs.** STATE, reports, history, and research are committed directly so they never add merges for the owner.
- **Reports**: children write to `docs/reports/<role>.md`. Send a message only for "done" or "decision needed," in 3 lines or fewer. The PMO reads reports in batches twice a day and passes only a summary to the PM.
- **Record the owner's words verbatim.** If you paraphrase, keep "owner's words" and "our reading" separate. Restate short reactions in one line and confirm before acting.
- Record decisions where the project already keeps them; otherwise one file per decision in `docs/decisions/`.

## 9. Git and PRs

Assumes Git and a host with pull requests (e.g. GitHub). Setup, labels, and the PR template: [references/git.md](references/git.md).

- **Branches**: `<role>/<issue>-<topic>` (e.g. `make/12-login-screen`). Branch from the latest main; never reuse.
- **Commits**: `<type>(<scope>): <summary>` (Conventional Commits). One change per commit. No secrets.
- **PRs**: one task per PR, about 400 changed lines at most. Draft while working. The body lists what was copied, differences from the mockup, test numbers, how to verify, and merge prerequisites.
- **Flow**: Builder adds `needs-check` → Checker posts pass/fail as a PR comment (`checked` / `needs-fix`) → PMO verifies merge order and batches → PM asks the owner to merge. Squash merges.
- **Check before stacking.** Never push onto a PR that passed or a branch already merged. Fixes go in a new PR.
- **Avoid conflicts.** One writer per file. Never make every PR touch the same list. Never give the same component to two Builders at once.
- **Keep one task list.** Either issues or the STATE table, not both. Map M0–M3 to milestones.
- Protect main: no pushes without a PR, and CI must pass before merging. The only exception is record files (add the agent's account to the bypass list, and have CI flag direct pushes that touch anything else). CI runs independently of what the Builder reports.

## 10. Cost

- At each checkpoint the PMO records every session's cost and context size, one line each, in STATE. Start measuring on Day 0.
- Put a daily cap per role in PLAN. When a role exceeds it, cut its scope or its context.
- Keep report and doc commits under 20% of all commits.
- What to measure and target values: [references/metrics.md](references/metrics.md).

## 11. Don'ts

- Treating the mockup as "inspiration." The mockup is the spec. Agree in advance on acceptable reasons to differ, and list every difference.
- Changing something the owner spent time deciding because the Checker objected. If "matching the mockup doesn't work," do not fix it; escalate to the owner.
- Treating "exited without errors" or "got a success code" as "done."
- Drifting to the easy metric (reporting success on a channel other than the target).
- Forwarding every child notification to the owner.

Project- or team-specific rules take precedence over this skill.
