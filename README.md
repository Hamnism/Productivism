# Productivism

**A Claude Code skill for running an autonomous, token-lean team of AI agent sessions that takes a product to real users — with far fewer interruptions for the owner.**

Running several AI sessions in parallel makes output grow fast. The bottlenecks show up elsewhere:

- No one defined the finish line, so the agents keep building.
- No one decided how the product reaches people, so no one comes.
- Long-running sessions get expensive. Almost all cost is context re-read on every turn, not text written.
- Triage, catch-up, "what next?", and approving every step fall back on the human.

`product-launch` fixes this with **roles, a cadence, and rules**: a numeric finish line, **a reach test before any real building**, a team that changes shape at each gate, a PM/PMO pair that keeps the owner out of the weeds, one short session per task that reports in files, and **a default of acting instead of asking**. The owner is asked only for gates, money, irreversible actions, secrets, visual sign-off, and high-risk merges; everything else is decided by the team and reported weekly.

It works from day zero of a new idea, and it can **join a product that is already built but has too few users**.

The skill itself is read only by the lead (the Day 0 conversation, PM, PMO). Worker sessions boot from a 60-line role brief that Day 0 compiles into the project, so they never pay for the skill.

## How it works

### The team

```mermaid
flowchart TD
    Owner(["👤 Owner<br/>gates · money · irreversible actions<br/>secrets · visual sign-off · high-risk merges"])
    Desk[["Owner desk · one pinned issue<br/>owner answers '1a 2b'"]]
    PM["PM · Top model<br/>fresh run weekly, at gates,<br/>or when the owner replies"]
    PMO["PMO · Standard model<br/>fresh scheduled run, twice a day<br/>STATE · starts cards · routine merges"]
    Owner <-->|"comments"| Desk
    Desk <-->|"weekly comment + up to 3 decisions / replies"| PM
    PM -->|"writes task cards (issues)"| Q[("Backlog")]
    Q -->|"oldest ready card"| PMO
    PMO -.->|"pmo-digest.md (≤30 lines)"| PM

    Cards["<b>One card = one fresh session = one PR</b><br/>Research · Spec (Top) · Design<br/>Builder (≤2 at once) · Checker (Top) · Assets"]
    Growth["Growth · Standard<br/>fresh run daily, from the M0 reach test"]
    Growth -.->|"reports"| PMO

    PMO -->|"boot prompt + task card"| Cards
```

- **Top** = the most capable model; **Standard** = one tier below. Judgment and catching mistakes get Top; producing volume gets Standard.
- **No session lives past its task.** PM, PMO, and Growth run as fresh scheduled sessions; every other session handles one task card and ends, so nobody pays for yesterday's context.
- Only the PM (and Design, for visuals) asks the owner, always on the owner desk issue.

### Context pipeline

```mermaid
flowchart TD
    Skill[["product-launch skill<br/>read by Day 0, PM, PMO only"]]
    Skill -->|"Day 0 compiles once"| Files["CLAUDE.md (≤50 lines)<br/>.claude/agents/&lt;role&gt;.md (≤60 lines each)<br/>PLAN · STATE"]
    Files -->|"CLAUDE.md + own brief +<br/>one task card"| W["Worker session<br/>one card, then ends<br/>starts at ≤15k tokens"]
    W -->|"append ≤7 lines"| R["docs/reports/&lt;role&gt;.md"]
    R -->|"new entries only"| PMO["PMO run (fresh, twice a day)<br/>starts at ≤30k tokens"]
    PMO -->|"overwrite ≤30 lines"| D["docs/reports/pmo-digest.md"]
    D --> PM["PM run (fresh, weekly / gate / owner reply)<br/>starts at ≤40k tokens"]
    PM -->|"one comment"| O(["👤 Owner desk issue"])
```

Every session pays for its context on every turn, so each one loads only what its job needs, and knowledge moves between sessions through small files instead of long conversations. Continuity lives in files: if it isn't written down, the next run doesn't know it.

### Stages and gates

```mermaid
flowchart TD
    D0(["Day 0 · 'let's build this'"]) --> M0
    DJ(["Day 0' · already built,<br/>too few users"]) -.->|measure, place on the map,<br/>compress docs| M2
    M0["M0 Reach test<br/>smallest public thing live in 3 days<br/>k outside responses · metrics verified"] --> G1{{"Gate · owner decides"}}
    G1 -->|continue| M1["M1 Build<br/>owner can use the first screen"]
    M1 --> G2{{"Gate · owner decides"}}
    G2 -->|continue| M2["M2 Reach<br/>N outside users"]
    M2 --> G3{{"Gate · owner decides"}}
    G3 -->|continue| M3["M3 Grow<br/>goal number reached"]
    M3 --> Ops(["Hand off to operations"])
    G1 & G2 & G3 -.->|shrink or stop| X(["Rescope or end"])
```

| Stage | Team |
|---|---|
| M0 | PM, PMO, research, Design, one Builder card, Growth |
| M1 | + Spec, Builders, Checker |
| M2 | Builder cards one at a time, Growth running experiments |
| M3 | Growth leads, then hand off to periodic evaluation |

**M1 does not start until outside people respond.** M0 puts the smallest public thing (one page, a waitlist, a hand-run trial) where the audience already is, within 3 days of plan approval, and counts outside responses. Below the target, the team changes the audience or channel and tries once more, or stops.

At every gate the owner chooses **continue, shrink, or stop**, and the next team. A project already in progress joins through **Day 0'**: measure, place it on the map (usually M2), compress its documents into a 150-line STATE and an append-only "no" list, and reshape the team. M2 and M3 run as growth experiments with judge dates. No next-stage work starts before its gate. A gate that slips a week must go to the owner.

### Reporting and decisions

```mermaid
sequenceDiagram
    participant B as Builder / Checker
    participant F as docs/reports/
    participant PMO
    participant PM
    participant O as Owner
    B->>F: append report (≤7 lines)
    Note over B,F: message only for "done" or "decision needed"
    PMO->>F: batch-read twice a day
    PMO->>PM: 30-line summary
    PM->>O: comment on the owner desk issue: weekly page + up to 3 numbered decisions
    O-->>PM: reply "1a 2b" (seen by the next PMO run, which starts a PM run)
    PM->>PM: record the owner's words verbatim, append any "no" to docs/rejected.md
```

Every message makes the receiver re-read its whole context, and some messaging tools stop on a confirmation prompt, so reports live in files and messages are for emergencies. Questions to the owner are batched on one issue, checked against the append-only `docs/rejected.md` first, and asked immediately only when work is blocked and waiting makes it worse. The owner answers in one line and never has to keep a chat open.

### Pull requests

```mermaid
flowchart TD
    A["make/12-login-screen<br/>draft PR"] -->|own tests pass| B["needs-check"]
    B -->|PMO batches ~3 PRs| C{"Checker"}
    C -->|Fix first| D["needs-fix"]
    D -->|Builder fixes| B
    C -->|OK| E["checked<br/>push nothing more"]
    E --> R{"Touches an<br/>owner-merge path?"}
    R -->|no · routine| P["PMO merges, in batch"]
    R -->|yes| O["owner-merge<br/>owner merges, in batch"]
    P --> G[("main · squash")]
    O --> G
```

Records (`STATE`, the "no" list, reports, history, research, experiments) go straight to main. Routine PRs, including free dependencies that pass a license check, are merged by the PMO once the Checker passes them and CI is green. Only PRs touching owner-merge paths wait for the owner: spec, design, plan, decisions, payments, auth, deploy config, destructive migrations, and the team's own guard rails (`.claude/`, `.github/`, metrics scripts). Code owners enforce this only when the agents have their own GitHub identity; with the owner's account it is a rule, not a guard.

## Key rules

| Rule | Default |
|---|---|
| Before building | reach test: public in 3 days, k outside responses |
| Session length | one task card per session, in its own git worktree; PM, PMO, Growth as fresh scheduled runs |
| Cost tracked | per merged PR, per new outside user, and days to the first 10 outside users |
| Startup size | worker ≤15k, PMO ≤20k, PM ≤40k tokens; every routine session starts from its brief |
| Asking the owner | one pinned issue; numbered decisions; one-line answers |
| Research | at every gate, the parts and tools the next stage needs, before its tasks are written |
| Plan usage | recorded every run; the team slows itself down when the pace would hit the limit; the owner is asked before 80% |
| Who loads the skill | Day 0, Day 0', and the PM at a gate; routine PM and PMO runs start from their briefs |
| Recording an owner answer | a record, committed straight to main; it never opens another PR for the owner |
| Shell commands | one simple command per call, so allow lists match and nothing stops on a prompt |
| PR size | ~400 changed lines |
| Report/doc commits | about 20% of all commits or less |
| Research and experiments | The team starts and stops them without asking, within the budget in `PLAN.md` |
| Growth experiments | at most 3 at once, each with a judge date |
| Owner load | counted weekly; must not rise two weeks in a row |

## Which plan do you need?

Estimated from two past launches at current API prices; not yet measured with this skill. A launch costs roughly $10 a day (API-equivalent) while testing reach, $12–45 a day while building, and about $8 a day while growing.

| Plan | Fit |
|---|---|
| API | Pay for what you use; set the total in the plan |
| Ultra | Comfortable; several projects can share it |
| Max | Fits; watch the top model's own weekly limit |
| Pro | Use the light profile: cheaper models, one session at a time |

Headless runs report the plan's usage, so the team records it on every run, slows down on its own when it is running ahead, and asks the owner before 80% of the weekly limit.

## Scope

From the idea, or from wherever the project is now, until the first numeric goal is reached (M0–M3). Already public but below the goal? It's in scope. Organic reach (search, links, mentions, communities, listings, social) is in scope. Not included: operations after the goal is reached, paid ads and campaigns, legal and accounting.

Don't use it for bug fixes or work a single session can finish in a few days — setting up the team costs more than it saves.

## How sure is each rule?

Rules in `SKILL.md` are marked, so agents know which ones to follow strictly and which to adapt. Any unmarked number in the references is a hypothesis.

- *(tested)* — applied in a past launch, effect measured.
- *(from failure)* — the failure it prevents was observed; the fix is not yet proven.
- *(hypothesis)* — estimated from past numbers, not yet tried.

## What we don't know yet

- **No launch has reached its goal with this skill yet.** It comes from two launches that did not.
- The token savings (one card per session, fresh PM/PMO runs, compiled briefs) are arithmetic from past numbers, not measured.
- Splitting models into Top and Standard has not been compared side by side.
- The reach test and the owner desk issue have not been run.
- Agents usually cannot read their own token usage, so cost numbers need the environment or a script; the skill does not ship one yet.

## Install

**As a Claude Code plugin** (recommended):

```
/plugin install productivism --marketplace Hamnism/productivism
```

On older Claude Code versions, add the marketplace first:

```
/plugin marketplace add Hamnism/Productivism
/plugin install productivism@productivism
```

**Or copy the skill folder** into `~/.claude/skills/` (just for you) or `.claude/skills/` in a repository (shared with the project):

```bash
git clone https://github.com/Hamnism/Productivism.git
cp -r Productivism/skills/product-launch ~/.claude/skills/
```

Then start a conversation with "let's build 〈idea〉". The agent asks four questions (who it's for, the success number, the deadline, the budget) and drafts the launch plan.

## Files

```
.claude-plugin/             Plugin and marketplace manifests
evals/                      Behavior eval cases
skills/product-launch/
  SKILL.md                 Core (loaded every time the skill is used)
  references/
    start.md               Day 0 and Day 0' (joining mid-flight)
    pipeline.md            Who reads what; role briefs; boot prompt; fresh PM/PMO runs
    roles.md               Source for the role briefs
    templates.md           PLAN, CLAUDE.md, STATE, report formats
    files.md               Repository layout, owners, sizes, naming
    git.md                 Branches, commits, PRs, labels, merge flow
    asking.md              When and how to ask the owner (rarely)
    growth.md              Experiments and organic-reach tactics
    metrics.md             What to measure and target values
    types.md               App vs. media products
    claude-code.md         Setting it up in Claude Code
```

The core is kept short; references are read only when needed.

## Evaluation

`evals/` holds behavior cases run with `claude plugin eval` (each case runs with and without the plugin; traces show whether the skill was actually invoked). v0.4.2, 2 runs per case:

| Case | With plugin | Skill invoked | Without |
|---|---|---|---|
| "Let's build 〈new product〉" asks for who / numeric goal / deadline / budget and proposes a reach test before building | 2/2 | 2/2 | 0/2 |
| "Launched, almost no users" measures first and runs growth as experiments | 2/2 | 2/2 | 1/2 |
| Bug-fix question stays a bug fix | 2/2 | 0/2 | 2/2 |
| One-line edit stays a one-line edit | 2/2 | 0/2 | 2/2 |
| Builder with a task card (no "don't load the skill" hint) does its task without loading the skill | 2/2 | 0/2 | 2/2 |

Small sample, and these check only the first reply, not a running team. Rerun with `claude plugin eval . --runs 5` before relying on it.

## Where this came from

Distilled from two multi-agent product launches. Both produced plenty of code and almost no users, and most of the spend went to long-running sessions re-reading their own context. The rules here are what we would have done from day one.

## License

[MIT](LICENSE)
