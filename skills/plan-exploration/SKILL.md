---
name: plan-exploration
description: Use before planning a new story/ticket, or when asked to scope, find affected files, or assess impact. Produces an evidence-backed context report (docs, files, reuse, constraints, tests, risks). Not for bug tracing or implementation.
---
# Plan exploration

1. Clarify the goal. Ask only if essential information is missing (max 3 questions) - search agents no questions
2. Orient, docs first:
   a) Read relevant `**/docs/**/*.md` (docs directories can occur multiple times) and the `index.md` of affected areas, then manifests (pom.xml, package.json, build.gradle).
   b) Docs lead: they define the intended state; code is verified against them.
   c) If code deviates from docs, report it as docs/code drift (bug or sync issue). Do not fix either side during exploration.
3. Search broadly, read narrowly: find candidates via search, read only relevant files/symbols.
4. Trace: goal → affected area → constraints → architecture → exact files/classes → tests.
5. Reuse: identify at least one existing pattern to reuse or extend before designing anything new; if none exists, record that explicitly.
6. Impact: integration points, API contracts, regression areas.
7. Cache verified paths/symbols in the plan. Implementation starts from them; re-search only if a path fails to resolve or is insufficient.

**Done when:** docs and code findings cite paths/symbols, drift is reported, reuse is resolved, and risks/uncertainties are listed (unverified items marked as assumption). Do not implement.

**Output:** see `output-template.md`