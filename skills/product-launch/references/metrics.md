# What to measure

The PMO measures these at each checkpoint and writes them to STATE. Targets are starting values; revise them with your own numbers after the first project.

## Product numbers

| Measure | Target | Source |
|---|---|---|
| Goal metric (outside people) | The number in PLAN | Must match an external source (analytics, search console, etc.) in order of magnitude |
| Time to gate | Escalate the gate decision once the date slips by a week | PLAN |

## Team numbers

| Measure | Target | If off |
|---|---|---|
| Per-turn context | Under 300k tokens | Rotate |
| Session age | Under 3 days | Rotate |
| Daily cost per resident session | The cap in PLAN | Cut scope or context |
| Checker first-pass rate | — | If it drops, do more paper review |
| Share of paper reviews that found issues | — | Don't skip reviews while it is high |
| Pixel diff vs. mockup (copy tasks) | Under 1% | Fix first |
| Startup reading | ≤30k tokens; STATE ≤200 lines | Move old sections to history |
| PM turns per owner message | 5 or fewer | Relay less |
| Share of report/doc commits | 20% or less | Stop reporting for reporting's sake |
| Owner actions (answers, approvals, merges, prompts clicked) | Falling week over week | If it rises two weeks in a row, batch more or move items to the team |
| Prompts that stopped a session | 0 | Remove the step that needs it (usually messaging) |
| Re-asked questions already in "Rejected / not doing" | 0 | Fix STATE so the list is read |
| Experiments running | ≤3 | Stop the weakest |
| Experiments past their judge date | 0 | Judge today |

## Reading the cost

- Cost is roughly "context length × number of turns." Output is a small fraction.
- The price of one turn is roughly proportional to the context at that moment. The same task can cost several times more in a long-running session.
- At the same context, Standard models are much cheaper than Top models. Put Standard on the roles that produce volume.
- Reading 3 messages in one batch cuts re-reading to a third. Verifying 3 small fixes in one batch cuts the Checker's cost to a third.
- Adding roles never lowers daily cost. Parallel sessions simply add up.

## Loop interval

- While outside traffic is zero to single digits, run daily. A tighter loop has nothing to judge.
- Above 100 a day, every 12 hours.
