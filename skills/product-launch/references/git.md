# Git and PRs

Assumes Git and a host with pull requests (e.g. GitHub). Examples use GitHub and the `gh` CLI.

## 1. Day 0 setup

- **Protect main**: no pushes without a PR; CI must pass before merging.
- **Allow direct writes to record files only** (the ones marked "direct to main" in files.md §3: `docs/STATE.md`, `docs/reports/`, `docs/history/`, `docs/research/`, `docs/experiments/`). GitHub protection cannot exempt individual paths, so combine two things:
  1. Add the account (or GitHub App) the agents use to the bypass list for the PR requirement.
  2. Add a CI check that fails when a direct push to main (a commit not tied to a PR) touches anything other than record files. When it fails, the PMO reverts it and has it resubmitted as a PR.
- **Merge method**: squash. One PR becomes one commit on main, which is easy to revert.
- **Owner-merge paths**: list them in `CLAUDE.md` and in a `CODEOWNERS` file with the owner as code owner, and turn on "require review from code owners." PRs touching these paths then need the owner; every other PR can be merged by the PMO. Typical paths: `spec/`, `design/`, `CLAUDE.md`, `docs/PLAN.md`, `docs/decisions/`, `docs/strategy/voice.md`, payment and auth code, deploy and infrastructure config, migrations that drop or rewrite data, and dependency manifests (so cost and license terms get a look).
- **Labels** (so the PMO can count without reading PR contents):

| Label | Meaning | Set by |
|---|---|---|
| `role:<role>` | Which role's PR | Author |
| `needs-check` | Checker's turn | Author |
| `needs-fix` | Fix first | Checker |
| `checked` | Passed; push nothing more | Checker |
| `owner-merge` | Touches an owner-merge path; only the owner merges | PMO (or automatically from CODEOWNERS) |
| `blocked` | Stuck waiting on something | Anyone |

- **Milestones**: map GitHub milestones to M0–M3 and link issues and PRs to them, so the distance to each gate is visible as a count.

## 2. Branches

- Name: `<role>/<issue>-<topic>` (e.g. `make/12-login-screen`, `check/15-payment-flow`, `research/18-auth-providers`). Omit the number if there is no issue.
- Lowercase letters, digits, hyphens; 40 characters max.
- **Branch from the latest main.** Never reuse old branches.
- **Never use a merged branch.** Check with `gh pr view <branch> --json state` before pushing. If merged, branch again from the latest main.
- **Never push onto a PR labeled `checked`.** Fixes and additions go in a new PR.
- If main moves and conflicts: before verification, update your own branch to main. After verification, tell the PMO and let it decide the order.
- Force-push only to your own branch, and only before verification. Never to main or anyone else's branch.

## 3. Commits

- Format: `<type>(<scope>): <summary>` (Conventional Commits)
  - `type`: `feat`, `fix`, `test`, `docs`, `refactor`, `chore` (config, tooling)
  - `scope`: the component touched (e.g. `auth`, `checkout`, `state`)
  - Example: `feat(auth): build login screen to match mockup`
- One change per commit. The body says why (the diff shows what).
- Never commit secrets, `.env`, or credentials. Add `.gitignore` on Day 0.
- Keep record commits (`docs(state)`, `docs(report)`) under 20% of all commits.

## 4. Pull requests

- **Size**: aim for about 400 changed lines at most. For bigger work, send the PMO a split plan first.
- **Title**: same format as commits.
- **Draft while working.** Mark ready for review after your own tests pass, and add `needs-check`.
- **Body template**:

```markdown
## Purpose
〈1–2 lines. Issue #〈n〉〉
## Copied from
〈mockup/spec files and sections〉
## Differences from mockup/spec
| Where | Difference | Reason |
(or "none")
## Tests
Tests I ran: passed 〈n〉 / total 〈m〉  Command: `〈〉`
## How to verify
〈steps for the Checker; for UI, the URL and actions〉
## Merge prerequisites
〈PRs that must merge first, or "none"〉
```

- Do not touch a PR after opening it. Push to it only to address review findings, and only before it passes.

## 5. Verify and merge

1. The Builder adds `needs-check`.
2. The PMO batches about 3 PRs and starts a Checker.
3. The Checker posts pass/fail as a PR comment and switches the label to `checked` or `needs-fix`. The comment starts with "OK" or "Fix first," with severity.
4. The PMO collects `checked` PRs and verifies merge order (`gh pr view --json mergeable,baseRefName`, prerequisite PRs) and that CI passed.
5. **Routine PRs: the PMO merges them**, in order, in one batch, and lists them in the weekly table. *(hypothesis)*
6. **PRs labeled `owner-merge`: the PM asks the owner to merge**, in order, as one batch ([asking.md](asking.md) §7).
7. After merging, the PMO updates STATE and deletes the branches.

If a routine PR merged by the PMO causes a problem, revert it with a new PR first and investigate second.

## 6. Avoiding conflicts

- One writer per file (files.md §3).
- Never let every PR touch one shared list or table. Split it into one section per file.
- Never give the same component to two Builders at once. The PMO checks the work-in-progress table for overlap before assigning.
