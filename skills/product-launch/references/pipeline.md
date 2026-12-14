# Context pipeline

Every session pays for its context on every turn. This pipeline makes sure each session loads only what its job needs, and that knowledge moves between sessions through small files instead of long conversations.

## 1. Who reads what

| Layer | Written by | Read by | Size |
|---|---|---|---|
| This skill (SKILL.md; references on demand) | — | Day 0 conversation, PM, PMO | ~4k tokens core |
| `CLAUDE.md` | PM (at Day 0, then by PR) | Everyone | ≤50 lines |
| `.claude/agents/<role>.md` (role brief) | Day 0, recompiled by the PM at each gate | That role only | ≤60 lines |
| Task card (in the session's first prompt) | PMO or PM | That session only | ≤20 lines |
| `docs/STATE.md`, own section | PMO | That role | ≤60 lines per section |
| Spec, design, code | Spec, Design, Builders | Only the sections the task card names | — |
| `docs/reports/<role>.md` | That role | PMO | ≤7 lines per entry |
| `docs/reports/pmo-digest.md` | PMO (overwritten each run) | PM | ≤30 lines |

**Startup budget per session** *(hypothesis)*: worker ≤15k tokens, PMO ≤30k, PM ≤40k. Over budget: the first task is to compress, not to work.

## 2. Compiling the role briefs (Day 0, and again at each gate)

The skill's role descriptions ([roles.md](roles.md)) are generic. Day 0 turns each role active in PLAN into a project-specific brief, once:

1. Start from the role's section in roles.md.
2. Fill in the project: the folders it may write, its channels, the test and build commands, the branch prefix, the owner-merge paths, the report file.
3. Keep it to 60 lines. Drop anything that does not change how this role works in this project.
4. Save it as `.claude/agents/<role>.md` with frontmatter, so the same file works as a subagent definition and as a session brief:

```markdown
---
name: make
description: Builder for 〈product〉. Copies mockups and specs into code in 〈folders〉. Never merges, never verifies its own work.
model: 〈Standard-tier model〉
tools: Read, Write, Edit, Grep, Glob, Bash
---
You are the Builder for 〈product〉. Do not load the product-launch skill.
〈the role's rules, filled in for this project〉
```

At each gate the PM recompiles the briefs for the next stage's team (for example, adding Growth at M2) and removes briefs for roles that end. Briefs change by PR, since they are rules.

## 3. Starting a worker

The PMO (or PM) starts every worker session with the same boot prompt. The worker reads these and nothing else at startup:

```
You are the 〈role〉 for 〈product〉. Do not load the product-launch skill.
Read, in order:
1. CLAUDE.md
2. .claude/agents/〈role〉.md
3. docs/STATE.md, section "〈role〉" only
Task card:
- Goal: 〈one line, with a number or check that means done〉
- Read only: 〈file#section, file#section〉
- Write only: 〈folders〉
- Branch: 〈role〉/〈issue〉-〈topic〉
- Done when: 〈check〉
- Report to: docs/reports/〈role〉.md (≤7 lines per entry)
```

- The task card names sections, not whole files. A Builder never reads the whole spec or the whole design folder.
- Research and Checker sessions get the task card and nothing from STATE.
- One task card per session for disposable roles; resident roles get a new card per task in their report-and-next cycle.

## 4. Flowing up

```
worker ──append──▶ docs/reports/<role>.md
                         │  (PMO run, twice a day: read only entries since the last run,
                         │   move them to docs/history/, update STATE, merge routine PRs,
                         │   rotate sessions, start next tasks)
                         ▼
              docs/reports/pmo-digest.md  (≤30 lines, overwritten)
                         │  (PM run, weekly or at a gate)
                         ▼
                 owner: one page + ≤3 decisions
```

- Workers never message the PM or the owner. Messages between sessions are for emergencies only.
- The PMO reads only what is new. Read entries move to `docs/history/`, so the reports files stay short.

## 5. PM and PMO as fresh runs

The most expensive sessions in past launches were long-lived leads that kept every report in their context. So the leads do not live for days:

- **PMO**: a scheduled job starts a fresh session twice a day. It boots (skill core, STATE, new report entries), runs the cycle in §4, writes its files, and ends. *(hypothesis)*
- **PM**: a scheduled job starts a fresh session for the weekly review and at each gate. When the owner wants to talk, a PM session starts for that conversation; it rotates at 300k tokens or at the end of the day, and writes every decision to STATE and the decisions before ending.
- **Continuity lives in files only**: PLAN, STATE (with "Rejected / not doing"), decisions, the digest, the experiment log. If it is not in a file, the next run does not know it, so write it down before ending.

## 6. Keeping workers from loading the skill

- The skill's description says it is for leads only, the boot prompt and every brief say "Do not load the product-launch skill," and SKILL.md tells a worker that starts reading it to stop.
- In Claude Code, local workers can be started with `--agent <role>` (the brief becomes the session's agent) and `--disable-slash-commands` (no skills load at all). See [claude-code.md](claude-code.md).
- The PMO checks each worker's first report for its context size. A worker that starts above its budget gets restarted with a tighter task card.
