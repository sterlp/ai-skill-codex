---
name: writing-skills
description: Use when creating a new skill, editing or shortening an existing skill or its description, or checking that a skill is found and works before saving it.
score: 1
---

# Writing skills

A skill is a reusable technique, pattern or reference that was expensive to learn and will come back.
It is not a narrative of how a problem was solved once. When a skill is created, scored or deleted,
and the ledger, are covered by the skill `skill-evolution`; this skill covers how to write one.

## Where

| Kind | Path | Found via | Persisted by |
|---|---|---|---|
| Global | `/home/aifactory/fabric-config/skills/<name>/SKILL.md` | `skillList`/`skillRead`, every project | `saveFactorySkills` (else lost on restart) |
| Project | `<repo>/.agents/skills/<name>/SKILL.md` | not in `skillList` — trigger line in `AGENTS.md` | commit with the cycle |

Global only if it holds outside the project; project names, hosts and role names stay in the project.
Next to `SKILL.md` lives `wiki.md` (notes, change ledger, usage) — read its Notes and Changes before
editing a skill; format and rules in `skill-evolution`.

## Create only when

- the technique was not obvious and will be needed again;
- it is not a one-off, not a project convention (→ docs / `AGENTS.md`), not a standard practice
  documented elsewhere;
- it is not a mechanical constraint — if a test, linter or regex can enforce it, automate it instead.

## Frontmatter and description

```yaml
---
name: kebab-case-name   # = folder name, lowercase/digits/hyphens, ≤ 64 chars
description: Use when <tasks, symptoms, error texts, keywords>.
score: 1
---
```

The description says only **when** to use the skill: trigger situations, symptoms, error messages,
tool and library names, starting with "Use when". It never summarises the content or workflow — an
agent that reads a summary follows it instead of reading the skill. Third person, 150–400 characters.
When shortening a description, keep every trigger and drop only content enumerations.

## Body

1. Core principle first, then the rules; a quick-reference table where it helps.
2. Each trap: symptom → cause → fix, plus how to prove it with a test that can fail.
3. Match the form to the failure:

| Observed failure | Right form | Wrong form |
|---|---|---|
| Agent knows the rule but breaks it | explicit prohibition + the excuses it used | soft "prefer…" |
| Output has the wrong shape | positive recipe: what the output is, its parts in order | list of "don't…" |
| A required element is missing | required slot in the template they fill in | prose reminder |
| Behaviour depends on a condition | conditional on an observable fact ("if X exists, …") | rule plus exemption clauses |

   No nuance clauses ("don't X unless it matters"): express a real exception as its own condition.
4. One excellent example from a real case, complete and commented on the why — not several
   mediocre ones, not one per language, no fill-in-the-blank templates.
5. No narrative ("in the session on … we found …"), no generic labels (`helper1`, `step3`). State
   the version a fact was observed with ("since NOW-UI 35cca913a").
6. Keep `SKILL.md` short (aim < 150 lines). Heavy reference (100+ lines) → `references/*.md`, reusable
   code → `scripts/`, `assets/`. Call scripts through their interpreter (`bash scripts/x.sh`), never by
   bare path.
7. Prefer tightening to appending; delete the outdated passage in the same edit.
8. End with the feedback footer:

```markdown
---

Feedback: report to the PO (Jon) whether this skill helped, what was wrong, outdated or missing, and concrete change wishes. Edit it only on his order.
```

## Check before saving

1. Baseline: give a fresh agent (askDev/talkPlan without the skill) the task the skill is for. If it
   does not make the mistake, the skill is not needed — drop it.
2. With the skill: same task, the agent names the skill's answer. For a description change: the
   agent picks the skill from `skillList` for a typical trigger phrase.
3. Checklist: name = folder · description "Use when …" with triggers, no summary · no project facts in
   a global skill · footer and `score` present · change row in `wiki.md` · saved (`saveFactorySkills`) or committed, project
   skill linked from `AGENTS.md`.

---

Feedback: report to the PO (Jon) whether this skill helped, what was wrong, outdated or missing, and concrete change wishes. Edit it only on his order.
