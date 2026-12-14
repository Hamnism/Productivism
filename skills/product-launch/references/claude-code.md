# Setting this up in Claude Code

Tool names and availability differ by environment (local, cloud, version). Below are the ideas, with examples.

## Resident roles are sessions; disposable roles can be subagents

| Role | Best fit | Why |
|---|---|---|
| PM, PMO, Builder, Growth | Separate sessions | They hold long-lived state and are the unit of rotation |
| Research, Checker, Assets | A separate session or a subagent | They finish in one task. A subagent starts with fresh context and returns only its answer |

- A subagent's answer lands in the caller's context. Keep answers to one page and have the details written to files.
- Even as a subagent, the Checker never runs inside the Builder's conversation. It runs in a context separate from the Builder's.

## Starting workers without the skill

Role briefs live in `.claude/agents/<role>.md` ([pipeline.md](pipeline.md) §2), so one file serves both ways:

- **As a subagent**: the brief is the subagent's definition.
- **As a local session**: `claude --agent make --disable-slash-commands` starts a session whose agent is the brief and where no skills load.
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
      "Bash(npm run:*)"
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

Trim or extend to match your tools. Categories: [asking.md](asking.md) §1. Never allow secrets, production deploys, or anything that moves money. The PMO also needs `gh pr merge` for routine PRs. This example has not been tested as-is; verify it in your environment.

## Owner-merge paths with code owners

```
# .github/CODEOWNERS
/spec/                    @〈owner〉
/design/                  @〈owner〉
/CLAUDE.md                @〈owner〉
/docs/PLAN.md             @〈owner〉
/docs/decisions/          @〈owner〉
/docs/strategy/voice.md   @〈owner〉
```

Turn on "require review from code owners" for main. PRs touching these paths wait for the owner; everything else can be merged by the PMO.

## Measuring cost and context

- Locally, check `/context` (context size) and `/cost` (spend).
- For cloud sessions, read usage from the session-info tool your environment provides.
- At each checkpoint the PMO writes each session's numbers, one line each, to the roster in STATE.

## Scheduled work

- Run the PMO and the PM's weekly review as scheduled jobs that **start a fresh session each time**, not as wake-ups of a long-lived session. Each run's prompt is the role's prompt from the brief plus "read only entries since the last run."
- Worker schedules (if any) belong to the worker's session; recreate them on rotation and stop the old ones.

## Where to put this skill

- Just for you: `~/.claude/skills/product-launch/`
- Shared with a project: `.claude/skills/product-launch/` in the repository
