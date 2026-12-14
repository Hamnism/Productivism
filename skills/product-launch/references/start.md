# Starting: Day 0 and Day 0'

Both end the same way: an approved PLAN, compiled role briefs, a queue of task cards, and a team that runs on its own.

## 1. Day 0 (the "let's build this" conversation)

The agent in that conversation does the following, in order.

1. **Ask the owner four things**, in one message: who it is for / the success number (channel, metric, number) / the deadline / the budget (API dollars, or the subscription plan and how much of its weekly limit this project may use). Say in the same message that the first milestone is a reach test: a small public thing in front of outside people within 3 days, before any real building. Then stop and wait for the answers; start nothing else in this first reply.
2. **Once the owner answers, start two research tasks**: tech (building blocks for the product, and tools for the team's own work such as review, QA, and measuring cost) and market (competitors, pricing, where the audience gathers). Use the boot prompt in [pipeline.md](pipeline.md) §3; results go to files only. Continue with step 3 while they run.
3. **Write the launch plan** (`docs/PLAN.md`, template in [templates.md](templates.md)): the one-line goal, distribution hypothesis, **the reach test** (what goes public, on which channels, how many outside responses count as k, by when), M0–M3 exits and dates, team per stage, decision calendar, stop conditions, budget (with per-role daily caps, the cost baseline, and the owner's weekly time for posting), and what not to build. Approving the plan approves the posts on the reach-test channels.
4. **Lay the foundation**:
   - `CLAUDE.md` (≤50 lines): invariants, ownership table, owner-only actions, owner-merge paths ([templates.md](templates.md) §3).
   - `docs/STATE.md`, `docs/rejected.md` (empty), `docs/reports/`.
   - **Role briefs** for the M0–M1 team in `.claude/agents/<role>.md` ([pipeline.md](pipeline.md) §2).
   - **The owner desk**: one pinned issue labeled `owner-desk`, where the PM and Design ask and the owner answers ([asking.md](asking.md) §4).
   - **The backlog**: the first two weeks of task cards as issues, reach-test cards first ([pipeline.md](pipeline.md) §4).
   - Tool permissions, `.gitignore`, branch protection, labels, `CODEOWNERS`, M0–M3 milestones ([git.md](git.md) §1). If the agents push with the owner's own GitHub account, say so in CLAUDE.md: code-owner review is then a rule, not a guard ([git.md](git.md) §1).
   - Scheduled jobs: PMO twice a day, Growth daily, PM weekly ([pipeline.md](pipeline.md) §6), each recording the plan's usage ([claude-code.md](claude-code.md) §Plans).
   - Models and concurrency matched to the owner's plan ([claude-code.md](claude-code.md) §Plans).
5. **Once the owner approves the plan**, end the Day 0 conversation. From here the team runs on its own within the plan; the reach test starts with the first PMO run.

## 2. Day 0' (joining a project already in progress)

Use this when the product already exists (built, maybe launched) but has not reached its first numeric goal. *(from failure: a launched product with near-zero outside users had no entry point)*

1. **Measure where you are.** Pull the current numbers and cross-check them against an external source (analytics, search console, store console). If they cannot be trusted, fixing measurement is the first job.
2. **Place the project on the stage map.**
   - No numeric goal, or metrics not trustworthy → **M0**.
   - Nobody outside has ever responded to it, and the core is not built → **M0** (run the reach test).
   - Outside people have shown interest, but the owner cannot yet use the core → **M1**.
   - It works, but outside users are below the M2 number → **M2**.
   - M2 reached, goal not yet → **M3**.
3. **Shrink the reading.** Compress the existing CLAUDE.md to ≤50 lines, and the handoff, decision, and operations documents into `docs/STATE.md` (≤150 lines). Put every past "no" into `docs/rejected.md`, one line each, so nobody asks again. Move the rest to `docs/history/`. If any session's startup reading is over its budget, this comes before anything else. *(from failure: one project's sessions started at 115k–160k tokens)*
4. **Write the PLAN from what exists.** Ask the owner only for what is missing among the four Day 0 questions, in one message. Record the starting numbers as the baseline, and the previous setup's cost per merged PR (or per day) as the cost baseline.
5. **Compile role briefs** for the stage's team, replace any long-lived role prompts with them, open the owner desk issue, and write the next two weeks of task cards as issues.
6. **Reshape the team to the stage.** Close every long-lived session. For M2, that usually means Builder cards one at a time, a daily Growth run, and PM and PMO as scheduled fresh runs.
7. **Once the owner approves the plan**, the team runs on its own.

## 3. What Day 0 / Day 0' leaves behind

```
CLAUDE.md
.claude/agents/<role>.md      one per active role (≤60 lines)
.claude/settings.json
.github/CODEOWNERS
docs/PLAN.md                  approved, with the reach test (Day 0)
docs/STATE.md
docs/rejected.md              append-only "no" list
docs/reports/                 empty
issues                        owner desk (pinned) + two weeks of task cards
scheduled jobs                PMO twice a day, Growth daily, PM weekly
```
