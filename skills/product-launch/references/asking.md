# Asking the owner

The point of the team is that it runs on its own. **The default is to act.** The owner's time is the most expensive resource in the project: ask rarely, and when you ask, make one exchange enough to decide.

There are two kinds of permission.

- **Tool permission**: the confirmation prompt when an agent uses a tool. Settle it in configuration on Day 0, and design the work so no prompt is ever needed.
- **Decision permission**: gates, money, irreversible actions, and the other items on the owner's list. Batch them and ask in a fixed format.

## 1. Tool permission (confirmation prompts)

Assume the owner cannot click prompts in child sessions. A session stuck on a prompt stays stuck for hours.

| Category | Examples | Configuration |
|---|---|---|
| Always allow | Reading files; writing files in your own area; running tests; commit and push to your own branches; opening, commenting on, and (PMO) merging routine PRs | Allow list |
| Never allow | Force-push to main; deleting others' branches; deploying to production; reading secrets; anything that moves money | Keep off the allow list (put on the deny list) |
| Case by case | Connecting a new external service; adding a dependency with cost or license terms | The child doesn't do it; writes it in its report for the PMO |

**Some prompts cannot be removed by an allow list.** For example, in some environments messaging between sessions asks for confirmation even when the tool is on the allow list. *(from failure)* So:

- Children report by writing files (`docs/reports/<role>.md`), never by messaging. Messages are for emergencies only.
- The PMO and PM read files on a schedule instead of waiting for messages.
- If a child stalls on a prompt anyway, the PMO notes it in STATE and restarts the child with that step removed. Never make the owner click a child's prompt.

Claude Code configuration example: [claude-code.md](claude-code.md).

## 2. Who decides what

| Level | Who | Examples | To the owner |
|---|---|---|---|
| **Decide yourself** | Each role | How to build within your area, which tests to add, branch operations | Nothing |
| **Decide, then report** | PM, PMO, Growth | Session rotations; team changes within the plan; build order; research and experiments within budget; merging routine PRs; stopping a failed experiment; adding a free, license-compatible dependency | In the weekly table |
| **Ask first** | PM asks | Gates; spending over budget; scope changes; irreversible actions; new external accounts or paid services; a new kind of external post; dependencies with cost or restrictive license terms | In the format below |
| **Owner only** | Owner | Merging owner-merge PRs; money, pricing, ads; entering secrets; visual sign-off; expanding scope | The owner does it |

When unsure, ask whether it can be undone. **Reversible: decide, then report. Irreversible: ask first.** Most things are reversible.

## 3. When to ask

- **Before asking, check** "Rejected / not doing" and "Waiting on owner" in STATE, and the decisions. If the question was already settled, follow the decision. Re-ask only with new evidence, and say what the new evidence is. *(from failure)*
- **Ask immediately** only when both are true: work is blocked, and waiting makes things worse (cost grows, something becomes irreversible, or a deadline will be missed).
- **Batch everything else.** The PM queues questions under "Waiting on owner" in STATE and asks them in the weekly table or at a gate. Even urgent items are batched to at most once a day.
- **Never ask mid-task about things you are already allowed to do.** No "may I continue?" or "is this OK?"; proceed.
- **Never wait idle on the owner.** A blocked role writes "blocked on owner: 〈item〉" in its report and moves to its next task.
- **Always ask at gates**: continue / shrink / stop, and the next team.

## 4. Who asks

- **Only the PM** asks the owner. Design asks directly about visuals.
- Child roles never ask the owner directly. They write "Decision needed" in their report; the PMO batches it for the PM, and the PM decides it if it is not on the owner's list.
- Never ask the same thing from two roles.

## 5. Format

```
[Decision needed] 〈one line〉
Context: 〈2 lines max; enough to decide without anything else; never just a link〉
Options:
1. 〈option〉 (recommended) — Gain: 〈〉 Cost: 〈〉 Price: 〈money, days〉
2. 〈option〉 — Gain: 〈〉 Cost: 〈〉 Price: 〈〉
Deadline: 〈when, and what stops if undecided〉
If no answer: 〈reversible: proceed with the recommendation / irreversible: stop and wait〉
Verified / unverified: 〈〉
```

- One decision per question. Don't bundle.
- 2–4 options, recommendation first.
- Make the question self-contained. Assume the owner does not remember the earlier thread.
- State cost in money and days. Never "a bit" or "quite a lot."
- **State the no-answer fallback up front.** Reversible work proceeds with the recommendation after the deadline. Irreversible work waits until the owner answers.

## 6. After the answer

- Record the owner's words verbatim in the decision record. If you paraphrase, keep "owner's words" and "our reading" separate.
- If the answer is "no," add it to "Rejected / not doing" in STATE: one line, the reason, a short quote.
- Restate short replies ("nice," "hmm") in one line and confirm before acting.
- Remove the item from "Waiting on owner."

## 7. Asking for merges (owner-merge PRs only)

Routine PRs are merged by the PMO and only listed in the weekly table. Only owner-merge PRs ([git.md](git.md) §5) are sent to the owner:

```
[Ready to merge] 2 owner-merge PRs, in this order
1. #24 docs(spec): auth contract v2 — verified, no prerequisites (touches spec/)
2. #27 feat(billing): plan change flow — verified, after #24 (touches payments)
Order checked with tools (mergeable, prerequisite PRs). Routine PRs merged this week: 9.
```
