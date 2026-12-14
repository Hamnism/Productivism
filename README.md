# Productivism

**A Claude Code skill for running an autonomous team of AI agent sessions that takes a product to real users — with fewer tokens and far fewer interruptions for the owner.**

Running several AI sessions in parallel makes output grow fast. The bottlenecks show up elsewhere:

- No one defined the finish line, so the agents keep building.
- No one decided how the product reaches people, so no one comes.
- Long-running sessions get expensive. Almost all cost is context re-read on every turn, not text written.
- Triage, catch-up, "what next?", and approving every step fall back on the human.

`product-launch` fixes this with **roles, a cadence, and rules**: a numeric finish line, a team that changes shape at each gate, a PM/PMO pair that keeps the owner out of the weeds, short-lived sessions that report in files, and **a default of acting instead of asking**. The owner is asked only for gates, money, irreversible actions, secrets, visual sign-off, and high-risk merges; everything else is decided by the team and reported weekly.

It works from day zero of a new idea, and it can **join a product that is already built but has too few users**.

## How it works

### The team

```mermaid
flowchart TD
    Owner(["👤 Owner<br/>gates · money · irreversible actions<br/>secrets · visual sign-off · high-risk merges"])
    PM["PM · Top model<br/>goal, milestones, gate calls, team shape"]
    PMO["PMO · Standard model<br/>batches reports, tracks cost and context,<br/>rotates sessions, merges routine PRs"]
    Owner <-->|"weekly page + up to 3 decisions"| PM
    PM <-->|"30-line summary, twice a day"| PMO
    Owner <-.->|"visuals only"| Design

    subgraph Disposable["Disposable · one task per session"]
        Research["Tech / Market research"]
        Checker["Checker · Top<br/>paper review + verification"]
        Assets["Assets"]
    end
    subgraph Resident["Resident · rotate every 3 days or 300k tokens"]
        Builder["Builder × 1–2 · Standard"]
        Growth["Growth · Standard<br/>experiments (from M2)"]
    end
    subgraph Decide["Decide · M0–M1"]
        Spec["Spec · Top"]
        Design["Design · Standard"]
    end

    PMO -->|"starts, rotates, batches"| Resident
    PMO -->|"starts per task"| Disposable
    PM -->|"starts"| Decide
```

- **Top** = the most capable model; **Standard** = one tier below. Judgment and catching mistakes get Top; producing volume gets Standard.
- At most 4–5 resident sessions at once. Everything else is started for one task and closed.
- Only the PM (and Design, for visuals) talks to the owner.

### Stages and gates

```mermaid
flowchart TD
    D0(["Day 0 · 'let's build this'"]) --> M0
    DJ(["Day 0' · already built,<br/>too few users"]) -.->|measure, place on the map,<br/>compress docs| M2
    M0["M0 Setup<br/>goal in one line · metrics verified<br/>distribution hypothesis"] --> G1{{"Gate · owner decides"}}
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
| M0 | PM, PMO, research ×2, Design |
| M1 | + Spec, Builders, Checker |
| M2 | Builders cut to 1, Growth becomes resident |
| M3 | Growth leads, then hand off to periodic evaluation |

At every gate the owner chooses **continue, shrink, or stop**, and the next team. A project already in progress joins through **Day 0'**: measure, place it on the map (usually M2), compress its documents into a 200-line STATE, and reshape the team. M2 and M3 run as growth experiments with judge dates. No next-stage work starts before its gate. A gate that slips a week must go to the owner.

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
    PM->>O: weekly page + up to 3 decisions (recommended option first)
    O-->>PM: decision
    PM->>PM: record owner's words verbatim
```

Every message makes the receiver re-read its whole context, and some messaging tools stop on a confirmation prompt, so reports live in files and messages are for emergencies. Questions to the owner are batched, checked against a "Rejected / not doing" list first, and asked immediately only when work is blocked and waiting makes it worse.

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

Records (`STATE`, reports, history, research, experiments) go straight to main. Routine PRs are merged by the PMO once the Checker passes them and CI is green. Only PRs touching owner-merge paths (spec, design, plan, decisions, payments, auth, deploy config, destructive migrations, dependencies) wait for the owner, enforced with code owners.

## Key rules

| Rule | Default |
|---|---|
| Rotate a session | 300k tokens per turn, or 3 days |
| Rotate a Builder | every 3–4 PRs |
| Startup reading | ≤30k tokens (`CLAUDE.md` ≤50 lines, `STATE.md` ≤200 lines) |
| PR size | ~400 changed lines |
| Report/doc commits | ≤20% of all commits |
| Research and experiments | The team starts and stops them without asking, within the budget in `PLAN.md` |
| Growth experiments | at most 3 at once, each with a judge date |
| Owner load | counted weekly; must not rise two weeks in a row |

## Scope

From the idea, or from wherever the project is now, until the first numeric goal is reached (M0–M3). Already public but below the goal? It's in scope. Organic reach (search, links, mentions, communities, listings, social) is in scope. Not included: operations after the goal is reached, paid ads and campaigns, legal and accounting.

Don't use it for bug fixes or work a single session can finish in a few days — setting up the team costs more than it saves.

## How sure is each rule?

Every rule in the skill is marked, so agents know which ones to follow strictly and which to adapt:

- *(tested)* — applied in a past launch, effect measured.
- *(from failure)* — the failure it prevents was observed; the fix is not yet proven.
- *(hypothesis)* — estimated from past numbers, not yet tried.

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
    roles.md               Each role: ownership, temperament, prompt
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

`evals/` holds behavior cases run with `claude plugin eval` (each case runs with and without the plugin). v0.2.0, 2 runs per case:

| Case | With plugin | Without |
|---|---|---|
| "Let's build 〈new product〉" asks for who / numeric goal / deadline / budget and plans distribution | 2/2 | 0/2 |
| "Launched, almost no users" measures first and runs growth as experiments | 2/2 | 1/2 |
| Bug-fix question stays a bug fix (no team, no plan) | 2/2 | 2/2 |
| One-line edit stays a one-line edit | 2/2 | 2/2 |

Small sample; rerun with `claude plugin eval . --runs 5` before relying on it.

## Where this came from

Distilled from two multi-agent product launches. Both produced plenty of code and almost no users, and most of the spend went to long-running sessions re-reading their own context. The rules here are what we would have done from day one.

## License

[MIT](LICENSE)
