# Asking the owner

The owner's time is the most expensive resource in the project. Ask less often, and when you ask, make one exchange enough to decide.

There are two kinds of permission.

- **Tool permission**: the confirmation prompt when an agent uses a tool. Settle it in configuration on Day 0 so no prompts appear during work.
- **Decision permission**: direction, money, publishing, and similar decisions. Batch them and ask in a fixed format.

## 1. Tool permission (confirmation prompts)

Assume the owner cannot click prompts in child sessions. A session stuck on a prompt stays stuck for hours.

| Category | Examples | Configuration |
|---|---|---|
| Always allow | Reading files; writing files in your own area; running tests; commit and push to your own branches; opening PRs; commenting on PRs; messaging between sessions | Allow list |
| Never allow | Force-push to main; deleting others' branches; deploying to production; reading secrets; anything that moves money | Keep off the allow list (put on the deny list) |
| Case by case | Connecting a new external service; adding a dependency | The child doesn't do it; asks the PMO, who escalates to the PM |

- A child stuck on a prompt is a configuration gap. The PMO fixes the configuration and notes it in STATE. Never make the owner click a child's prompt.
- Claude Code configuration example: [claude-code.md](claude-code.md).

## 2. Four levels of decision

| Level | Who | Examples | To the owner |
|---|---|---|---|
| **Decide yourself** | Each role | How to build within your area, which tests to add, branch operations | Nothing |
| **Decide, then report** | PM | Session rotations, team changes within the plan, build order, research within budget | In the weekly table |
| **Ask first** | PM asks | Over-budget spend, scope changes, gates, new external services or accounts, dependencies with cost or license terms, irreversible actions, publishing policy | In the format below |
| **Owner only** | Owner | Merges, money/pricing/ads, publishing and new kinds of external posts, entering secrets, visual sign-off, expanding scope | The owner does it |

When unsure, ask whether it can be undone. Reversible: decide, then report. Irreversible: ask first.

## 3. When to ask

- **Ask immediately** only when both are true: work is blocked, and waiting makes things worse (cost grows, something becomes irreversible, or a deadline will be missed).
- **Batch everything else.** The PM queues questions under "Waiting on owner" in STATE and asks them in the weekly table or at a gate. Even urgent items are batched to at most once a day.
- **Never ask mid-task about things you are already allowed to do.** Don't ask "may I continue?" or "is this OK?"; proceed.
- **Always ask at gates**: continue / shrink / stop, and the next team.

## 4. Who asks

- **Only the PM** asks the owner. Design asks directly about visuals.
- Child roles never ask the owner directly. They write "Decision needed" in their report; the PMO batches it for the PM.
- Never ask the same thing from two roles. Before asking, the PM checks "Waiting on owner" for duplicates.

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
- **State the no-answer fallback up front.** Reversible work may proceed with the recommendation after the deadline. Irreversible work stops until the owner answers.

## 6. After the answer

- Record the owner's words verbatim in the decision record. If you paraphrase, keep "owner's words" and "our reading" separate.
- Restate short replies ("nice," "hmm") in one line and confirm before acting.
- Remove the item from "Waiting on owner" and create the decision file.
- Never ask the same question again without new evidence.

## 7. Asking for merges

```
[Ready to merge] 3 PRs, in this order
1. #21 feat(auth): login screen — verified, no prerequisites
2. #23 fix(auth): resend on rapid clicks — verified, after #21
3. #24 docs(spec): auth contract v2 — verified, no prerequisites
Order checked with tools (mergeable, prerequisite PRs).
```
