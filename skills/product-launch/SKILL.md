---
name: product-launch
description: Run an autonomous team of AI agent sessions that takes a product, web media site, or multi-week feature to its first numeric goal while rarely asking the owner for permission. Covers the team (PM, PMO, research, spec, design, build, verify, growth), numeric milestones and gates, joining a project already in progress, growth experiments, the decision cadence, the Git and PR flow, when the owner must be asked, and session rotation and cost rules. Use when someone says "let's build this", when a launched product has too few users, when starting or rotating agent sessions, at weekly reviews, and at gate decisions. Do not use for bug fixes, small features, work one session can finish, or products that already reached their goal.
---

# Product launch

Goal: **an agent team that runs on its own and ships something outsiders actually use, with as few tokens and as few owner interruptions as possible.**

When you run several AI sessions in parallel, output grows fast. The bottlenecks show up elsewhere:

- Nobody defined the finish line, so the agents keep building.
- Nobody decided how the product reaches people, so nobody comes.
- The longer a session runs, the more the same task costs. Almost all of the cost is the context re-read on every turn, not the text written.
- Triage, catching up, deciding the next move, and approving things fall back on the owner (the human).

This skill prevents that with roles, a cadence, and rules. **The default is to act.** The owner is asked only for the short list in §6; everything else is decided by the team and reported afterwards.

## How sure each rule is

Rules carry one of three marks. Follow them accordingly.

- *(tested)*: applied in a past launch and the effect was measured. Follow it.
- *(from failure)*: the failure it prevents was observed; the fix itself is not yet proven. Follow it, and note in your report if it does not fit.
- *(hypothesis)*: estimated from past numbers, not yet tried. Adapt it to the situation, and record what you did instead and why.

## When to use

**Use**
- When starting a new product, web media site, or a multi-week feature ("let's build this" = Day 0, §3).
- When a product is already built or launched but has not reached its first numeric goal, for example it works but nobody comes (join mid-flight = Day 0', §4).
- When starting or rotating sessions, at weekly reviews, and at gate decisions.

**Do not use**
- For bug fixes, small features, or work one session finishes within 3 days. Setting up the team costs more than it saves.
- For products that already reached their first numeric goal (see Scope).

## Scope

**In scope**: from the idea, or from wherever the project is now, until the first numeric goal is reached (M0–M3). Whether the product is already public does not matter; what matters is whether the goal number has been reached. Getting outside users without paying for them (search, backlinks, mentions, communities, listings, social) is in scope. Deciding how to reach people before building is the core of this skill.

**Out of scope**
- Operations after the goal is reached: ongoing improvements, incident response, support, long-running measurement and evaluation.
- Paid acquisition: ads, paid campaigns, sponsorships.
- Legal, accounting, and pricing decisions (the owner decides).

At the M3 gate, hand the following to whoever runs operations: the PLAN results, STATE, the measurement setup, the experiment log, the channel-owner table, and the voice rules.

## 1. Principles

1. **Define the finish line in numbers.** The goal is one line with channel, metric, number, and deadline. If any of the four is missing, do not start building. *(from failure)*
2. **Write the distribution plan before building.** Do not build without a hypothesis for where the first 10 users come from. While outside traffic is zero, build the mechanisms that reach people before adding pages or features. *(from failure)*
3. **Reshape the team at every stage.** Building and distributing need different roles. Gates also decide which roles to remove. *(from failure)*
4. **The builder and the verifier are separate sessions.** A builder's "all tests pass" is not reliable. *(tested)*
5. **Review on paper before building.** Having designs and mockups read before any code is written is the cheapest, most effective check. *(tested)*
6. **Put rules in files before work starts.** The mockup is the spec; voice rules; invariants. Rules that live only in chat cause the same correction to repeat across roles. *(tested)*
7. **Keep sessions short.** Rotate when the per-turn context exceeds 300k tokens or after 3 days, whichever comes first. *(hypothesis: cost tracks context size (tested); the threshold is not)*
8. **Report in files; keep messages minimal.** Every message received makes the receiver re-read its entire context, and some messaging tools stop on a confirmation prompt. *(from failure)*
9. **Act by default.** If it is not on the owner's list (§6), decide, do it, and report. A child blocked on the owner moves to its next task instead of waiting. *(from failure)*

## 2. Team

Responsibilities, temperament, and prompts for each role: [references/roles.md](references/roles.md).

| Group | Role | Model | Lifetime |
|---|---|---|---|
| Steering | **PM**: goal, milestones, gate calls, team changes, distribution hypothesis | Top | Resident, rotate every 3 days |
| Steering | **PMO**: batch-reads reports, tracks progress/cost/context, runs rotations, keeps STATE, merges routine PRs | Standard | Resident, rotate every 3 days |
| Research | **Tech research** / **Market research** | Standard | One question per session, disposable |
| Decide | **Spec** (contracts between components) | Top | M0–M1 |
| Decide | **Design** (mockups, wording, motion) | Standard | M0–M1, then as needed |
| Build | **Builder** | Standard | 1–2 resident, rotate every 3–4 PRs |
| Verify | **Checker** (paper review before building, re-verification after) | Top | Disposable, one per batch |
| Grow | **Growth** (experiments, reach mechanisms, voice rules) | Standard | Hypothesis at M0, resident from M2 |
| — | **Metrics** | None | Automated scripts |
| — | **Assets** (images, video) | Standard | As needed, disposable |

- **Top** means the most capable model; **Standard** means one tier below. Put Top on judgment and on catching mistakes; Standard is enough for producing volume. *(tested: a full launch ran with Standard builders and a Top checker catching their mistakes; never compared side by side with Top builders)*
- PM and PMO are split so that heavy judgment (Top) and counting/batching/merging (Standard) run on different models. *(hypothesis: the extra layer may add relaying; check the PM's daily cost against a single-lead setup)*
- At most **4–5 resident sessions at once: PM, PMO, 1–2 Builders, and (from M2) 1 Growth.** Everything else is started per task and closed when done. Adding roles never lowers daily cost; parallel sessions simply add up. *(from failure)*
- Only **PM and Design** talk to the owner directly. PMO never does.
- Each folder or channel has exactly one owning role. To change something you do not own, ask that role; do not edit.

## 3. Day 0 (the "let's build this" conversation)

The conversation where someone says "let's build this" is Day 0. The agent in that conversation does the following, in order.

1. **Ask the owner four things**, in one message: who it is for / the success number (channel, metric, number) / the deadline / the budget.
2. **Start two research tasks**: tech (building blocks, existing components) and market (competitors, pricing, acquisition channels). Continue with step 3 while they run.
3. **Write the launch plan** (`docs/PLAN.md`, template in [references/templates.md](references/templates.md)): the one-line goal, distribution hypothesis, M0–M3 exits and dates, team per stage, decision calendar, stop conditions, budget, and what not to build.
4. **Lay the foundation**: `CLAUDE.md` (invariants, ownership table, owner-only actions), `docs/STATE.md`, tool permissions, `.gitignore`, branch protection, labels, owner-merge paths, and M0–M3 milestones ([references/git.md](references/git.md) §1).
5. **Once the owner approves the plan**, start the PM and PMO sessions and hand over. From here the team runs on its own within the plan.

Differences by product type (app vs. media): [references/types.md](references/types.md). How to set this up in Claude Code: [references/claude-code.md](references/claude-code.md).

## 4. Day 0' (joining a project already in progress)

Use this when the product already exists (built, maybe launched) but has not reached its first numeric goal. *(from failure: a launched product with near-zero outside users had no entry point)*

1. **Measure where you are.** Pull the current numbers and cross-check them against an external source (analytics, search console, store console). If the numbers cannot be trusted, fixing measurement is the first job.
2. **Place the project on the stage map.**
   - No numeric goal, or metrics not trustworthy → **M0**.
   - The owner cannot yet use the core of the product → **M1**.
   - It works, but outside users are below the M2 number → **M2**.
   - M2 reached, goal not yet → **M3**.
3. **Shrink the reading.** Compress the existing handoff, decision, and operations documents into `docs/STATE.md` (≤200 lines), including the **"Rejected / not doing"** list taken from past decisions. Move the rest to `docs/history/`. If startup reading is over 30k tokens, this is the first task of the first session, before anything else. *(from failure: existing projects started at 115k–160k tokens)*
4. **Write the PLAN from what exists.** Ask the owner only for what is missing among the four Day 0 questions, in one message.
5. **Reshape the team to the stage.** For M2, that usually means 1 Builder, a resident Growth, and closing the other resident sessions.
6. **Once the owner approves the plan**, the team runs on its own. Record the starting numbers in STATE as the baseline for every later comparison.

## 5. Stages and gates

| Stage | Exit (in numbers) | Active roles |
|---|---|---|
| M0 Setup (Day 0–1) | One-line goal written; metrics running and matching an external source in order of magnitude; distribution hypothesis written | PM, PMO, Research, Design |
| M1 Build | Owner can use the first screen; designs passed paper review | + Spec, Builder, Checker |
| M2 Reach | N outside people used it (N is in the plan) | Builders down to 1; Growth becomes resident and runs experiments; market research on channels |
| M3 Grow | Goal number reached | Growth leads; 1 Builder; hand off to operations |

- **Do not start next-stage work before passing the gate.** At each gate the owner decides continue / shrink / stop and the next team. The PM brings a recommendation.
- If a gate date slips by a week, the PM must bring the gate decision to the owner. Never extend silently.
- **M2 and M3 run as experiments**: hypothesis (channel, metric, number, deadline) → action → judge date → stop what does not work. Experiment rules and a list of organic-reach tactics: [references/growth.md](references/growth.md). *(from failure)*

## 6. Asking the owner

Details: [references/asking.md](references/asking.md).

**The owner is asked only for these.** Everything else: decide, act, and report in the weekly table.

- Gates (continue / shrink / stop, the next team) and approving PLAN.
- Spending over the budget in PLAN, and scope changes.
- Irreversible actions (deleting data or accounts, publishing under a new name, anything that cannot be undone).
- Money, pricing, ads, and new external accounts or paid services.
- Entering secrets.
- Visual sign-off (Design asks directly).
- Merging owner-merge PRs (§10). Routine PRs are merged by the PMO.

Rules for asking:

- **Settle tool permissions on Day 0.** Some prompts cannot be removed by an allow list (e.g. messaging between sessions in some environments), so children report through files and message only in emergencies. A child stuck on a prompt is a design gap; the PMO restarts it without that step. *(from failure)*
- **Before asking, check "Rejected / not doing" in STATE and the decisions.** Never re-ask a settled question without new evidence. *(from failure)*
- **Ask immediately only when work is blocked and waiting makes things worse.** Otherwise queue it under "Waiting on owner" in STATE and ask in the weekly report or at a gate, at most once a day.
- **Only the PM asks** (Design for visuals). One decision per question, 2–4 options with a recommendation, self-contained wording, and the fallback if no answer comes: reversible work proceeds with the recommendation; irreversible work waits.

## 7. When to start research

The PM or PMO starts research on their own, without asking, within the budget in PLAN:

1. M0 or Day 0': one tech and one market task.
2. Before designing a new component: tech research before the Spec role starts.
3. When a Builder gets stuck on the same problem twice.
4. Entering M2: market research on acquisition channels.
5. When an experiment fails twice on the same channel: research on what works there.

Each answer is one file per question in `docs/research/`, one page long. Close the session when done. Procedure: the research section of roles.md.

## 8. Session rules

- **Rotation**: when per-turn context exceeds 300k tokens or after 3 days, whichever comes first. Builders also rotate every 3–4 PRs. Steps: the old session rewrites its section of STATE → the PMO starts the new one → the new one does one small task → stop the old session's schedules and close it → update the roster in STATE. *(hypothesis)*
- **Startup reading**: `CLAUDE.md` (≤50 lines) + `docs/STATE.md` (≤200 lines, ≤60 lines per role section) + your own role section. 30k tokens total at most; if over, the first task is to compress. History is appended to `docs/history/` and not read at startup. File layout, owners, sizes, and naming: [references/files.md](references/files.md). *(from failure)*
- **STATE always has a "Rejected / not doing" list**: one line per item, with the reason and a short quote of the owner's words. *(from failure)*
- **Records go straight to main; rules and content go through PRs.** STATE, reports, history, research, and experiment results are committed directly.
- **Reports**: children write to `docs/reports/<role>.md`. Messages between sessions are for emergencies only. The PMO reads reports in batches twice a day and passes only a summary to the PM.
- **Record the owner's words verbatim.** If you paraphrase, keep "owner's words" and "our reading" separate. Restate short reactions in one line and confirm before acting.
- Record decisions where the project already keeps them; otherwise one file per decision in `docs/decisions/`.

## 9. Measuring the owner's load

The team exists to take work off the owner. The PMO counts, every week, the owner's actions (answers, approvals, merges, prompts clicked) and the PM puts the count in the weekly table. If it rises two weeks in a row, the PM proposes what to batch or move to the team. *(hypothesis)*

## 10. Git and PRs

Assumes Git and a host with pull requests (e.g. GitHub). Setup, labels, and the PR template: [references/git.md](references/git.md).

- **Branches**: `<role>/<issue>-<topic>` (e.g. `make/12-login-screen`). Branch from the latest main; never reuse.
- **Commits**: `<type>(<scope>): <summary>` (Conventional Commits). One change per commit. No secrets.
- **PRs**: one task per PR, about 400 changed lines at most. Draft while working. The body lists what was copied, differences from the mockup, test numbers, how to verify, and merge prerequisites. *(hypothesis)*
- **Flow**: Builder adds `needs-check` → Checker posts pass/fail as a PR comment (`checked` / `needs-fix`) → **routine PRs: the PMO merges** them in batches after checking order and CI → **owner-merge PRs**: the PM asks the owner to merge, in batch. Squash merges. *(hypothesis: owner merging everything kept quality but its load on the owner was not measured)*
- **Owner-merge PRs** are those touching: spec, design (visual), `CLAUDE.md`, PLAN, decisions, voice rules, money or payments, auth or permissions, publishing or deploy configuration, data-destroying migrations, or dependencies with cost or license terms. List the paths in `CLAUDE.md` and enforce them with code owners.
- **Check before stacking.** Never push onto a PR that passed or a branch already merged. Fixes go in a new PR. *(from failure)*
- **Avoid conflicts.** One writer per file. Never make every PR touch the same list. Never give the same component to two Builders at once. *(tested)*
- **Keep one task list.** Either issues or the STATE table, not both. Map M0–M3 to milestones.
- Protect main: no pushes without a PR, and CI must pass before merging. The only exception is record files (add the agents' account to the bypass list, and have CI flag direct pushes that touch anything else).

## 11. Cost

- At each checkpoint the PMO records every session's cost and context size, one line each, in STATE. Start measuring on Day 0 (or Day 0').
- Put a daily cap per role in PLAN. When a role exceeds it, cut its scope or its context.
- Keep report and doc commits under 20% of all commits. *(from failure)*
- What to measure and target values: [references/metrics.md](references/metrics.md).

## 12. Don'ts

- Treating the mockup as "inspiration." The mockup is the spec. Agree in advance on acceptable reasons to differ, and list every difference. *(tested)*
- Changing something the owner spent time deciding because the Checker objected. If "matching the mockup doesn't work," do not fix it; escalate to the owner. *(from failure)*
- Treating "exited without errors" or "got a success code" as "done." *(from failure)*
- Drifting to the easy metric (reporting success on a channel other than the target). *(from failure)*
- Forwarding every child notification to the owner, or asking "may I continue?" mid-task. *(from failure)*
- Spending growth effort on measuring and daily reports instead of running experiments. *(from failure)*

Project- or team-specific rules take precedence over this skill.
