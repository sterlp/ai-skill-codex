---
name: skill-evolution
description: Grow a project's own skills from cycle experience — score every used skill per cycle (+1 helped, −1 hindered; 0 → rewrite, −1 → delete), create at most one new skill per cycle, migrate generic AGENTS*.md passages into skills, and keep a project wiki (patterns + ledger) so rejected proposals are not repeated. Use at cycle close / retro, in night cycles after each finished story, or when an agent proposes or criticises a skill.
---

# Skill evolution

Use once per cycle, after the review verdict and before approval. In night cycles: after each
finished story. This check never starts another review loop.

## Where things live (per project, committed with the cycle)

- `.agents/skills/<name>/SKILL.md` — executable skills: procedures, traps, checks. Frontmatter
  `score: <n>` records whether the skill pays off.
- `.agents/skills/wiki/index.md` — compact patterns (problem · root cause · proven response ·
  evidence). No `SKILL.md` in the folder, so it is never loaded as a skill.
- `.agents/skills/wiki/skill-impact.md` — ledger, one row per create/rewrite/delete/rejection.
- Wiki missing? Create both files with the headers below in the same cycle.

## What belongs in a skill

Only what was expensive to learn and will come back: a procedure, a trap, a hard-won fact — short,
with its applicability condition. Not one-off decisions, not traces, not a failure without a
solution. Business rules stay in feature docs, decisions in ADRs, session state in
`docs/memory.md`, how docs are written in the doc method, cross-project rules in the memory tool.

## Inputs

1. The agents' usefulness reports (the footer of every skill read) and review findings, especially
   "skill/instruction gap".
2. Skill proposals and problems from Dev/Plan reports and compaction summaries.
3. Generic, procedure-like passages in AGENTS*.md — migrate them, leave only the trigger
   ("X → skill y").
4. Corrections the PO had to repeat in this cycle.

## Loop

1. Score: for every skill used this cycle, at most ±1 — helped +1, hindered or wrong −1, unused 0.
   A new skill starts at `score: 1`.
2. Act on the score: `0` → rewrite (keeps 0, so the next miss deletes it); `−1` → delete. A plain
   correction is always allowed and leaves the score unchanged.
3. Create at most one new skill per cycle — the most expensive lesson. Grow by tightening, not by
   appending; a skill that keeps growing gets split or cut.
4. Check the ledger first: already rejected? Do not re-propose without new evidence.
5. Gate: a create, rewrite or delete needs evidence that it would have prevented the observed
   failure or keeps the success; otherwise drop it.
6. Record one ledger row per create/rewrite/delete/rejection; score-only changes need no row. A
   wiki pattern only when the lesson is reusable but not (yet) a procedure.
7. Hand over: trigger line in the agent file (e.g. AGENTS-DEV.md), skill path to Plan and Dev in the
   next cycle.

Agents write the skill content; the PO books the score and reads every change back. Promote a
project skill to a global one only after it proved useful in at least two projects.

## Wiki file headers

`wiki/index.md`:

```
# Skill knowledge

Compact catalog of reusable patterns learned from implementation iterations. Each entry states
problem · root cause · proven response · evidence.
```

`wiki/skill-impact.md`:

```
# Skill impact

Record accepted and rejected skill proposals so ineffective guidance is not proposed repeatedly.

| Date | Iteration | Skill | Proposal | Outcome | Evidence |
|---|---|---|---|---|---|
```
  
