# Setting this up in Claude Code

Tool names and availability differ by environment (local, cloud, version). Below are the ideas, with examples.

## Every role is a short session

No session lives past its task ([pipeline.md](pipeline.md) §3, §6).

| Role | Best fit | Why |
|---|---|---|
| PM, PMO, Growth | A scheduled job that starts a fresh session | They run on a cadence and keep their continuity in files |
| Builder, Spec, Design | A fresh session per task card | One card, one PR; the next card starts clean |
| Research, Checker, Assets | A fresh session or a subagent | They finish in one task. A subagent starts with fresh context and returns only its answer |

- A subagent's answer lands in the caller's context. Keep answers to one page and have the details written to files.
- Even as a subagent, the Checker never runs inside the Builder's conversation. It runs in a context separate from the Builder's.

## Starting workers without the skill

Role briefs live in `.claude/agents/<role>.md` ([pipeline.md](pipeline.md) §2), so one file serves both ways:

- **As a subagent**: the brief is the subagent's definition.
- **As a local session**: `git worktree add ../wt-12 -b make/12-login main`, then in that folder `claude --agent make --disable-slash-commands` starts a session whose agent is the brief and where no skills load. Start PM and PMO runs the same way (`--agent pm`, `--agent pmo`); only Day 0 and gate runs load the skill.
- **As a cloud session**: start it with the boot prompt from [pipeline.md](pipeline.md) §3; the prompt and the brief both say not to load the skill.

A permission rule that denies the skill for workers (e.g. a `Skill(...)` deny rule) may also be available in your version; verify before relying on it.

## Choosing the model

- For sessions, choose the model when starting the session.
- For subagents, set `model` in the frontmatter of `.claude/agents/<role>.md`.

```markdown
---
name: checker
description: Paper review of designs before building, and re-verification after. Never fixes the implementation.
tools: Read, Grep, Glob, Bash
model: 〈a Top-tier model〉
---
(Put the Checker section of roles.md here)
```

## Never stall on prompts

Start child sessions in a permission mode such as `acceptEdits`, and allow the tools they use in `.claude/settings.json`.

**An allow list does not remove every prompt.** In some environments, messaging between sessions asks for confirmation even when the tool is allowed. Don't build the flow on messages: children write reports to files, and the PMO reads them on a schedule. *(from failure)*

```json
{
  "permissions": {
    "allow": [
      "Edit",
      "Write",
      "Bash(git:*)",
      "Bash(gh pr:*)",
      "Bash(npm run:*)",
      "Bash(ls:*)",
      "Bash(head:*)",
      "Bash(tail:*)",
      "Bash(wc:*)",
      "Bash(mkdir:*)"
    ],
    "deny": [
      "Bash(git push --force:*)",
      "Bash(git push -f:*)",
      "Read(./.env)",
      "Read(./.env.*)"
    ]
  }
}
```

Allow lists match simple commands; a command joined with `&&`, `;`, or a pipe is refused unless every part is allowed, so the briefs tell agents to run one simple command per call. Some environments also refuse writes to `.claude/settings.json` from an agent: Day 0 proposes the file and the owner puts it in place. Trim or extend to match your tools. Categories: [asking.md](asking.md) §1. Never allow secrets, production deploys, or anything that moves money. The PMO also needs `gh pr merge` for routine PRs. This example has not been tested as-is; verify it in your environment.

## Owner-merge paths with code owners

```
# .github/CODEOWNERS
/spec/                    @〈owner〉
/design/                  @〈owner〉
/CLAUDE.md                @〈owner〉
/docs/PLAN.md             @〈owner〉
/docs/decisions/          @〈owner〉
/docs/strategy/voice.md   @〈owner〉
/.claude/                 @〈owner〉
/.github/                 @〈owner〉
/scripts/metrics/         @〈owner〉
```

Turn on "require review from code owners" for main. PRs touching these paths wait for the owner; everything else can be merged by the PMO. This is only enforced when the agents push with their own GitHub identity, not the owner's ([git.md](git.md) §1).

## Plans: matching the team to the owner's subscription

On a subscription (Pro, Max, Ultra), the limit is not dollars but a share of the plan: a rolling 5-hour window and a weekly window. The team must fit inside it, or work stops mid-week.

### Pick a profile on Day 0 *(hypothesis: estimates from past launches at current API prices, not measured)*

A launch run this way is estimated at about $10 a day (API-equivalent) in M0, $12–45 a day in M1 (the heaviest), and about $8 a day in M2.

| Plan | Profile | Top roles (PM, Spec, Checker) | Standard roles | Sessions at once | PMO runs |
|---|---|---|---|---|---|
| API (pay as you go) | Standard | Most capable model | One tier below | ≤3 | Twice a day |
| Ultra | Standard | Most capable model | One tier below | ≤3; several projects can share the plan | Twice a day |
| Max | Standard, watch the top model's own weekly limit | Most capable model where the plan includes it; otherwise one tier below | One tier below | ≤3 | Twice a day |
| Pro | **Light** | One tier below the most capable | Two tiers below | **1**: start cards one after another | Once a day |

- The light profile also batches more PRs per Checker run and pauses research between gates.
- When the plan or the model line-up changes, the PM re-picks the profile at the next gate.

### Reading the plan's usage

Headless runs report the plan's usage. With `claude -p --output-format stream-json --verbose`, the stream includes a `rate_limit_event` whose `rate_limit_info` carries each window's `utilization` (0–1) and `resetsAt`. *(observed in one environment, a 7-day window; field names may change, so check once on Day 0)*

- Wrap every scheduled run (PMO, Growth, PM, workers) so that the last `rate_limit_event` is appended to `docs/reports/usage.md` (time, window, utilization, reset), with the run's `total_cost_usd` from its result. This is a script's job, not the model's.
- **The percentage is plan-wide**: it includes everything else the owner does on the plan, so it cannot show this project's share. Use it for the limit guard below (it is what stops work), and track the project's own spend as the sum of its runs' `total_cost_usd`. *(from a dry run)*
- Where the environment does not expose it, the PMO writes "usage: unknown" and the PM asks the owner once a week for the `/usage` figure on the owner desk.

### Acting on it *(hypothesis)*

Compare usage with how far the window has run (pace = utilization − share of the window elapsed).

| Signal | Who | Does | Owner |
|---|---|---|---|
| 5-hour window ≥80% | PMO | Starts no new card until it resets | Nothing |
| 7-day pace ahead by 15 points or more | PMO | Slows down: one card at a time, cheaper model for Builder cards, Growth and PMO once a day, research paused | Listed in the weekly comment |
| 7-day ≥80% of the project's share | PM | Asks on the owner desk: a) slow down until the reset (recommended) b) buy extra usage or upgrade c) pause non-critical work. No answer: a) | One-line answer |
| 7-day ≥95% | PMO | Starts nothing new; running cards finish; waits for the reset | Nothing |

Extra usage and plan changes are money, so only the owner decides them.

## Measuring cost and context

- Locally, a person can check `/context` (context size) and `/cost` (spend). An agent usually cannot read its own usage, so workers write "n/a" rather than guess.
- For cloud sessions, read usage from the session-info tool your environment provides, if any.
- Where numbers are available, the PMO writes them to the cost table in STATE. Measuring this from session logs with a script is better than asking an LLM. *(not yet built)*

## Scheduled work

- Run the PMO (twice a day), Growth (daily), and the PM's weekly review as scheduled jobs that **start a fresh session each time**, not as wake-ups of a long-lived session. Each run's prompt is the role's prompt from the brief plus "read only what changed since the last run."
- Workers have no schedules of their own. The PMO starts each card as a new session.

## Where to put this skill

- Just for you: `~/.claude/skills/product-launch/`
- Shared with a project: `.claude/skills/product-launch/` in the repository
