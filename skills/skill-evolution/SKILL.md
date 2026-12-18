---
name: skill-evolution
description: Use at cycle close or retro, in night cycles after each finished story, when an agent reports on, proposes or criticises a skill, or when a lesson was expensive and will come back.
score: 4
---

# Skill evolution

Use once per cycle, after the review verdict and before approval. In night cycles: after each
finished story. This check never starts another review loop. How to write a skill: skill `writing-skills`.

## Where things live

- `<skill>/SKILL.md` — the executable skill: procedures, traps, checks. Frontmatter `score: <n>`.
- `<skill>/wiki.md` — the skill's memory, next to it, for global **and** project skills: notes,
  change ledger, usage. Every lane reads and writes the same file, so lessons from other projects
  are visible. `skillRead` loads only `SKILL.md`; the wiki costs nothing at load time. Missing?
  Create it with the template below when the first row is due.
- Global skills: `/home/aifactory/fabric-config/skills/<name>/` — after every change
  `saveFactorySkills`. Project skills: `<repo>/.agents/skills/<name>/` — committed with the cycle.
- Patterns without an owning skill (process lessons): `skill-evolution/wiki.md`. A project-only
  pattern that fits no skill: `<repo>/.agents/skills/wiki/index.md`.

## What belongs in a skill

Only what was expensive to learn and will come back: a procedure, a trap, a hard-won fact — short,
with its applicability condition. Not one-off decisions, not traces, not a failure without a
solution. Business rules stay in feature docs, decisions in ADRs, session state in
`docs/memory.md`, cross-project rules in the memory tool.

## Inputs

1. The agents' reports (footer of every skill): helped or not, what was wrong/outdated/missing,
   change wishes for description or content. Review findings, especially "skill/instruction gap".
2. Skill proposals and problems from Dev/Plan reports and compaction summaries.
3. Generic, procedure-like passages in AGENTS*.md — migrate them, leave only the trigger
   ("X → skill y").
4. Corrections the PO had to repeat in this cycle.

## Loop

1. Usage: for every skill used this cycle, one row in its `wiki.md` → Usage; keep the last 10
   (drop the oldest).
2. Score: per skill used, at most ±1 — helped +1, hindered or wrong −1, loaded but irrelevant 0
   (frequent ➖ hints at a too broad description). A new skill starts at `score: 1`.
3. Act on the score: `0` → rewrite (keeps 0, so the next miss deletes it); `−1` → delete a project
   skill; delete a global skill only after asking the user. A plain correction is always allowed and
   leaves the score unchanged.
4. Before proposing a change, read the skill's `wiki.md` → Changes: already rejected? Do not
   re-propose without new evidence.
5. Gate: a create, rewrite or delete needs evidence that it would have prevented the observed
   failure or keeps the success; otherwise drop it.
6. Create at most one new skill per cycle — the most expensive lesson. Grow by tightening, not by
   appending; a skill that keeps growing gets split or cut. A note in `wiki.md` → Notes is the step
   before: a reusable lesson that is not (yet) a procedure. Promote it into `SKILL.md` once it proved
   itself, and delete the note.
7. Record one row in `wiki.md` → Changes per create/rewrite/delete/rejection and per accepted
   content change; score-only changes need no row.
8. Hand over: trigger line in the agent file (e.g. AGENTS-DEV.md), skill path to Plan and Dev in
   the next cycle.

Agents write the skill content; the PO books score, usage and ledger and reads every change back.
Promote a project skill to a global one only after it proved useful in at least two projects —
move its `wiki.md` along.

## wiki.md template

Append rows only, newest last; edit just your own rows. Evidence may name a project and a path,
rules in `SKILL.md` stay project-neutral.

```
# <skill-name> — wiki

## Notes

### <Problem in one line>
- **Problem:** …
- **Root cause:** …
- **Proven response:** …
- **Evidence:** <project, date, review/test>

## Changes

| Date | Project | Proposal | Outcome | Evidence |
|---|---|---|---|---|

## Usage (last 10)

| Date | Project | Agent | Task | Result | Change wish | Info |
|---|---|---|---|---|---|---|
```

Result: ✅ helped · ❌ wrong or misleading · ➖ loaded, not relevant. Change wish: – · description ·
content · both — say what in Info.

---

Feedback: report to the PO (Jon) whether this skill helped, what was wrong, outdated or missing, and concrete change wishes. Edit it only on his order.
