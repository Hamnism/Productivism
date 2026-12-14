# Git and PRs

Assumes Git and a host with pull requests (e.g. GitHub). Examples use GitHub and the `gh` CLI.

## 1. Day 0 setup

- **Protect main**: no pushes without a PR; CI must pass before merging.
- **Allow direct writes to record files only** (the ones marked "direct to main" in files.md §3: `docs/STATE.md`, `docs/rejected.md`, `docs/reports/`, `docs/history/`, `docs/research/`, `docs/experiments/`). GitHub protection cannot exempt individual paths, so combine two things:
  1. Add the account (or GitHub App) the agents use to the bypass list for the PR requirement.
  2. Add a CI check that fails when a direct push to main (a commit not tied to a PR) touches anything other than record files. When it fails, the PMO reverts it and has it resubmitted as a PR.
- **Merge method**: squash. One PR becomes one commit on main, which is easy to revert.
- **Owner-merge paths**: list them in `CLAUDE.md` and in a `CODEOWNERS` file with the owner as code owner, and turn on "require review from code owners." PRs touching these paths then need the owner; every other PR can be merged by the PMO. Typical paths:
  - Rules and plans: `spec/`, `design/`, `CLAUDE.md`, `docs/PLAN.md`, `docs/decisions/`, `docs/strategy/voice.md`. Exception: a commit that only records an answer the owner already gave on the desk goes straight to main ([asking.md](asking.md) §6).
  - **The team's own guard rails**: `.claude/` (permissions and role briefs), `.github/` (CODEOWNERS and CI checks), `scripts/metrics/` (how results are counted). Otherwise an agent could widen its own permissions and have it merged as routine.
  - Payment and auth code, deploy and infrastructure config, migrations that drop or rewrite data.
- **Dependencies are routine**, with a CI check on licenses: a new dependency whose license is not on the project's allowed list, or that costs money, fails CI and the PMO labels the PR `owner-merge`. Free, allowed-license dependencies are merged by the PMO like any other PR.
- **Agents need their own GitHub identity for any of this to be enforced.** If the agents push with the owner's own account, the owner cannot approve those PRs as code owner (GitHub does not allow approving your own PR), and the bypass for record files lets that account push anything. Then owner-merge is a rule the agents follow, not a guard. Give the agents a separate account or a GitHub App (an owner task on Day 0), or write in CLAUDE.md that the guard is a rule only.
- **Labels** (so the PMO can count without reading PR contents):

| Label | Meaning | Set by |
|---|---|---|
| `role:<role>` | Which role's PR | Author |
| `needs-check` | Checker's turn | Author |
| `needs-fix` | Fix first | Checker |
| `checked` | Passed; push nothing more | Checker |
| `owner-merge` | Touches an owner-merge path; only the owner merges | PMO (or automatically from CODEOWNERS) |
| `blocked` | Stuck waiting on something | Anyone |
| `owner-desk` | The one pinned issue where the owner is asked and answers ([asking.md](asking.md) §4) | PM |

- **Milestones**: map GitHub milestones to M0–M3 and link issues and PRs to them, so the distance to each gate is visible as a count.
- **Task cards are issues** labeled `role:<role>` in the current milestone ([pipeline.md](pipeline.md) §4). One card, one branch, one PR.

## 2. Branches

- One worktree per card, **inside** the repository so the session may touch it: `git worktree add .wt/<issue> -b <role>/<issue>-<topic> main`, with `.wt/` in `.gitignore`. A folder outside the repository is refused by Claude Code's working-directory check *(from failure, dry run)*. Remove it after the merge.
- A fix round on an older branch first merges main into it (`git -C .wt/<issue> merge main`), so the session starts with the current briefs; a branch from before a brief change carries the old brief *(from failure: a Spec fix round ran with a stale brief without Bash)*.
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
- Keep record commits (`docs(state)`, `docs(report)`) under about 20% of all commits. *(hypothesis)* A PMO run makes one record commit, not one per file. Set CI to skip runs for changes under `docs/` only.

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

- Do not touch a PR after opening it. Fixes for review findings come from a new session started on the same card, and only before it passes.

## 5. Verify and merge

1. The Builder adds `needs-check`.
2. The PMO batches about 3 PRs and starts a Checker.
3. The Checker posts pass/fail as a PR comment and switches the label to `checked` or `needs-fix`. The comment starts with "OK" or "Fix first," with severity.
4. The PMO collects `checked` PRs and verifies merge order (`gh pr view --json mergeable,baseRefName`, prerequisite PRs) and that CI passed.
5. **Routine PRs: the PMO merges them**, in order, in one batch, and lists them in the weekly comment. *(hypothesis)*
6. **PRs labeled `owner-merge`: the PM asks the owner to merge** on the owner desk, in order, as one batch ([asking.md](asking.md) §7).
7. After merging, the PMO updates STATE and deletes the branches.

If a routine PR merged by the PMO causes a problem, revert it with a new PR first and investigate second.

## 6. Avoiding conflicts

- One writer per file (files.md §3).
- Never let every PR touch one shared list or table. Split it into one section per file.
- Never give the same component to two Builders at once. The PMO checks the work-in-progress table for overlap before assigning.
