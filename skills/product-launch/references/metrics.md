# What to measure

The PMO measures these at each checkpoint and writes them to STATE. Targets are starting values; revise them with your own numbers after the first project.

## Product numbers

| Measure | Target | Source |
|---|---|---|
| Goal metric (outside people) | The number in PLAN | Must match an external source (analytics, search console, etc.) in order of magnitude |
| Reach-test responses (M0) | ≥k in PLAN by the M0 gate | Signups, replies, clicks from outside; team and bots excluded |
| Days to the first 10 outside users | As few as possible; reported weekly from Day 0 | Same external source as the goal metric |
| Time to gate | Escalate the gate decision once the date slips by a week | PLAN |

## Team numbers

| Measure | Target | If off |
|---|---|---|
| Cost per merged PR | Below the baseline in PLAN | Find the session with the largest context and shrink it |
| Cost per new outside user (M2–M3) | Falling week over week | Stop the weakest experiment |
| Startup size per session | Worker ≤15k, PMO ≤30k, PM ≤40k | Tighten the task card or compress STATE |
| Sessions that loaded the skill without being PM/PMO/Day 0 | 0 | Fix the boot prompt or start options |
| Sessions that handled more than one card | 0 | Fix how the PMO starts cards |
| Cards stopped at half the context window | Few | Write smaller cards |
| Daily cost per role | The cap in PLAN | Cut scope or context |
| Plan usage, 7-day (subscription) | Below the share in PLAN, and not ahead of the week's elapsed time | Slow down ([claude-code.md](claude-code.md) §Plans) |
| Ready cards in the queue | At least a week's worth | PM tops up the backlog |
| Checker first-pass rate | — | If it drops, do more paper review |
| Share of paper reviews that found issues | — | Don't skip reviews while it is high |
| Pixel diff vs. mockup (copy tasks) | Under 1% | Fix first |
| STATE size | ≤200 lines | Move old sections to history |
| PM turns per owner message | 5 or fewer | Relay less |
| Share of report/doc commits | About 20% or less | One commit per PMO run; stop reporting for reporting's sake |
| Owner actions (desk comments, merges, prompts clicked) | Falling week over week | If it rises two weeks in a row, batch more or move items to the team |
| Prompts that stopped a session | 0 | Remove the step that needs it (usually messaging) |
| Re-asked questions already in `docs/rejected.md` | 0 | Put the check in the briefs and the PM prompt |
| Experiments running | ≤3 | Stop the weakest |
| Experiments past their judge date | 0 | Judge today |

## Reading the cost

- Cost is roughly "context length × number of turns." Output is a small fraction.
- The price of one turn is roughly proportional to the context at that moment. The same task can cost several times more in a long-running session.
- At the same context, Standard models cost less than Top models; check the current price ratio. If the gap is small, keeping contexts small matters more than the model split.
- Reading 3 messages in one batch cuts re-reading to a third, and verifying 3 small fixes in one batch cuts the Checker's cost to about a third. *(arithmetic, not measured)*
- A session that does one card and ends never pays for the previous card's context.
- Adding roles never lowers daily cost. Parallel sessions simply add up.

## How often Growth judges

- While outside traffic is zero to single digits, the daily Growth run is enough. A tighter loop has nothing to judge.
- Above 100 a day, Growth can run every 12 hours.
