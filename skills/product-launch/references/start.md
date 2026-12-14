# Starting: Day 0 and Day 0'

Both end the same way: an approved PLAN, compiled role briefs, and a team that runs on its own.

## 1. Day 0 (the "let's build this" conversation)

The agent in that conversation does the following, in order.

1. **Ask the owner four things**, in one message: who it is for / the success number (channel, metric, number) / the deadline / the budget.
2. **Start two research tasks**: tech (building blocks, existing components) and market (competitors, pricing, acquisition channels). Use the boot prompt in [pipeline.md](pipeline.md) §3. Continue with step 3 while they run.
3. **Write the launch plan** (`docs/PLAN.md`, template in [templates.md](templates.md)): the one-line goal, distribution hypothesis, M0–M3 exits and dates, team per stage, decision calendar, stop conditions, budget (with per-role daily caps and the cost baseline), and what not to build.
4. **Lay the foundation**:
   - `CLAUDE.md` (≤50 lines): invariants, ownership table, owner-only actions, owner-merge paths ([templates.md](templates.md) §3).
   - `docs/STATE.md` with empty sections, including "Rejected / not doing."
   - **Role briefs** for the M0–M1 team in `.claude/agents/<role>.md` ([pipeline.md](pipeline.md) §2).
   - Tool permissions, `.gitignore`, branch protection, labels, `CODEOWNERS`, M0–M3 milestones ([git.md](git.md) §1).
   - Scheduled jobs for the PMO (twice a day) and the PM (weekly) ([pipeline.md](pipeline.md) §5).
5. **Once the owner approves the plan**, end the Day 0 conversation. From here the team runs on its own within the plan.

## 2. Day 0' (joining a project already in progress)

Use this when the product already exists (built, maybe launched) but has not reached its first numeric goal. *(from failure: a launched product with near-zero outside users had no entry point)*

1. **Measure where you are.** Pull the current numbers and cross-check them against an external source (analytics, search console, store console). If they cannot be trusted, fixing measurement is the first job.
2. **Place the project on the stage map.**
   - No numeric goal, or metrics not trustworthy → **M0**.
   - The owner cannot yet use the core of the product → **M1**.
   - It works, but outside users are below the M2 number → **M2**.
   - M2 reached, goal not yet → **M3**.
3. **Shrink the reading.** Compress the existing handoff, decision, and operations documents into `docs/STATE.md` (≤200 lines), including a **"Rejected / not doing"** list taken from past decisions. Move the rest to `docs/history/`. If any session's startup reading is over its budget, this comes before anything else. *(from failure: existing projects started at 115k–160k tokens)*
4. **Write the PLAN from what exists.** Ask the owner only for what is missing among the four Day 0 questions, in one message. Record the starting numbers as the baseline, and the previous setup's cost per merged PR (or per day) as the cost baseline.
5. **Compile role briefs** for the stage's team, and replace any long-lived role prompts with them.
6. **Reshape the team to the stage.** For M2, that usually means 1 Builder, a resident Growth, PM and PMO as scheduled fresh runs, and closing the other long-lived sessions.
7. **Once the owner approves the plan**, the team runs on its own.

## 3. What Day 0 / Day 0' leaves behind

```
CLAUDE.md
.claude/agents/<role>.md      one per active role (≤60 lines)
.claude/settings.json
.github/CODEOWNERS
docs/PLAN.md                  approved
docs/STATE.md                 with "Rejected / not doing"
docs/reports/                 empty
scheduled jobs                PMO twice a day, PM weekly
```
