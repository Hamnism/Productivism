# Context pipeline

Every session pays for its context on every turn. This pipeline makes sure each session loads only what its job needs, that no session lives longer than one task, and that knowledge moves between sessions through small files instead of long conversations.

## 1. Who reads what

| Layer | Written by | Read by | Size |
|---|---|---|---|
| This skill (SKILL.md; references on demand) | — | Day 0 conversation, PM, PMO | ~4k tokens core |
| `CLAUDE.md` | PM (at Day 0, then by PR) | Everyone | ≤50 lines |
| `.claude/agents/<role>.md` (role brief) | Day 0, recompiled by the PM at each gate | That role only | ≤60 lines |
| Task card (an issue; pasted into the session's first prompt) | Day 0 lead, then the PM weekly | That session only | ≤20 lines |
| Spec, design, code | Spec, Design, Builders | Only the sections the task card names | — |
| `docs/reports/<role>.md` | That role | PMO | ≤7 lines per entry |
| `docs/reports/pmo-digest.md` | PMO (overwritten each run) | PM | ≤30 lines |
| `docs/STATE.md` | PMO | PM, PMO | ≤150 lines |
| `docs/rejected.md` | PM, Growth (append only) | Anyone about to propose or ask | One line per item |
| Owner desk issue | PM, Design, owner | PM | One comment per batch |

**Startup budget per session** *(hypothesis)*, counted as the tokens of the files read before the first action: worker ≤15k, PMO ≤30k, PM ≤40k. Over budget: the first task is to compress, not to work.

## 2. Compiling the role briefs (Day 0, and again at each gate)

The skill's role descriptions ([roles.md](roles.md)) are generic. Day 0 turns each role active in PLAN into a project-specific brief, once:

1. Start from the role's section in roles.md.
2. Fill in the project: the folders it may write, the hosts it may reach, its channels, the test and build commands, the branch prefix, the owner-merge paths, the report file.
3. Keep it to 60 lines. Drop anything that does not change how this role works in this project.
4. Save it as `.claude/agents/<role>.md` with frontmatter, so the same file works as a subagent definition and as a session brief:

```markdown
---
name: make
description: Builder for <product>. Copies mockups and specs into code in <folders>. One card, one PR. Never merges, never verifies its own work.
model: <Standard-tier model>
tools: Read, Write, Edit, Grep, Glob, Bash
---
You are the Builder for <product>. Do not load the product-launch skill.
<the role's rules, filled in for this project>
```

At each gate the PM recompiles the briefs for the next stage's team and removes briefs for roles that end. Briefs change by PR, since they are rules.

## 3. Starting a worker

Every worker session handles **one task card and then ends**. The PMO (or PM) starts it with the same boot prompt. The worker reads these and nothing else at startup:

```
You are the <role> for <product>. Do not load the product-launch skill.
Read, in order:
1. CLAUDE.md
2. .claude/agents/<role>.md
Task card (issue #<n>):
- Goal: <one line, with a number or check that means done>
- Read only: <file#section, file#section>
- Write only: <folders>
- Branch: <role>/<n>-<topic>
- Done when: <check>
- Report to: docs/reports/<role>.md (≤7 lines per entry), then end the session
```

- The task card names sections, not whole files. A Builder never reads the whole spec or the whole design folder.
- Workers never read STATE. Anything they need from it goes on the card.
- One card = one session = one PR (or one answer, one design, one batch of checks). The next card is a new session.
- A session that reaches half its context window before finishing stops, writes what is left in its report, and ends. The PMO splits the card.

## 4. The backlog

Task cards are issues labeled `role:<role>`, linked to the current milestone. Each body is a card in the format above.

- **Day 0 writes the first two weeks** of cards, reach-test cards first. Day 0' writes the next two weeks.
- **The PM tops it up weekly** so at least one week of cards is always queued, and writes the next stage's cards at each gate.
- **The PMO starts the oldest ready card** in the current milestone: its prerequisites are merged, and no branch or PR exists for it yet. The PMO only splits cards that ran over; it does not invent new work.
- An empty queue is a finding for the digest, not a reason to improvise.

## 5. Flowing up

```
worker ──append──▶ docs/reports/<role>.md
                         │  (PMO run, twice a day: read only entries since the last run,
                         │   move them to docs/history/, update STATE, merge routine PRs,
                         │   start ready cards, check the owner desk)
                         ▼
              docs/reports/pmo-digest.md  (≤30 lines, overwritten)
                         │  (PM run, weekly, at a gate, or when the owner has replied)
                         ▼
          owner desk issue: one comment + ≤3 numbered decisions
                         │  (owner replies "1a 2b")
                         ▼
          next PMO run sees the reply → starts a PM run to record it
```

- Workers never message the PM or the owner. Messages between sessions are for emergencies only.
- The PMO reads only what is new. Read entries move to `docs/history/`, so the reports files stay short.

## 6. Leads and Growth as fresh runs

The most expensive sessions in past launches were long-lived leads that kept every report in their context. So nothing lives for days:

- **PMO**: a scheduled job starts a fresh session twice a day. It boots (skill core, STATE, new report entries, PR labels, the owner desk, the latest plan usage), runs the cycle in §5, writes its files, and ends. *(hypothesis)*
- **Growth**: a scheduled job starts a fresh session daily from M0. It reads its brief and the experiment files that are running or due, acts, judges what is due, and ends.
- **PM**: a fresh session for the weekly review, at each gate, and when the PMO sees a new owner reply on the desk. If the owner wants to talk, a PM conversation session starts; it rotates at half its context window or at the end of the day, and writes every decision to files before ending.
- **Continuity lives in files only**: PLAN, STATE, rejected, decisions, the digest, the experiment log, the issues. If it is not in a file, the next run does not know it, so write it down before ending.

## 7. Keeping workers from loading the skill

- The skill's description says it is for leads only, the boot prompt and every brief say "Do not load the product-launch skill," and SKILL.md tells a worker that starts reading it to stop.
- In Claude Code, local workers can be started with `--agent <role>` (the brief becomes the session's agent) and `--disable-slash-commands` (no skills load at all). See [claude-code.md](claude-code.md).
- A worker that starts above its budget gets restarted with a tighter task card.
