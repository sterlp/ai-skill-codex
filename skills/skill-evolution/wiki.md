# skill-evolution — wiki

## Notes

### Rename cycles: inventory the CONSUMERS of the identifier, not its config sides
- **Problem:** A rename is inventoried along the places where the name is configured or registered. The readers of
  the old value — key mapping, derived file names, registry keys, display strings — are never enumerated; one of them
  silently stops resolving while the docs still claim the opposite.
- **Root cause:** The inventory asks "where is the name configured" instead of "who reads the name". An open point
  "measure X" was carried along as ⏳ instead of blocking the increment.
- **Proven response:** For naming/ID cycles, build the inventory from every consumer: full grep over accessor call
  sites, key resolution, derived file names, display strings and BDD lines in docs — not over doc file names. An open
  point "measure X" blocks the increment until the measurement is written into the doc.
- **Evidence:** llmpeon night cycle 2026-10-30 (agent rename `Peon-PO` → `Jon`): review REJECTED, the agent's
  standing-orders file was silently no longer resolved. Same in us4g-adapter: `AGENTS-PO.md` no longer loaded after
  the rename (2026-11-09).

### A skill exists but is not looked up — search both skill locations
- **Problem:** Dev reported "no NOW-UI skill under `.agents/skills`" while the global skill `now-ui` existed; a trap
  already solved in another project was re-learned.
- **Root cause:** Global skills (`skillList`) and project skills (`.agents/skills/`, not in `skillList`) are two
  places; the agent searched only one.
- **Proven response:** `AGENTS.md` names both locations; every skill ends with the feedback footer.
- **Evidence:** us4g-stub NOW-UI/font cycle 2026-12-16.

## Changes

| Date | Project | Proposal | Outcome | Evidence |
|---|---|---|---|---|
| 2026-08-31 | FORgE, us4g-adapter | Introduce a lightweight observe–consolidate–propose–validate–gate loop | Accepted | WikiSkill paper (Tang et al., 2026), review experience |
| 2026-11-09 | FORgE, mapa-manager, us4g-adapter | Seed wiki with the llmpeon pattern "Rename cycles: inventory the consumers"; status-flip sweep went to the built-in doc method instead | Accepted (Paul) | llmpeon night cycle 2026-10-30, review REJECTED BUG-1 |
| 2026-12-17 | us4g-stub | All global skills: descriptions shortened with "Use when", feedback footer to Jon, score 4 except `python-appservice-deploy` | Accepted (Paul) | Paul 2026-12-17 |
| 2026-12-17 | us4g-stub | Wiki moves into each skill (`<skill>/wiki.md`: notes, changes, usage last 10) instead of per-project `.agents/skills/wiki/`, so every lane sees the others' notes | Accepted (Paul) | Paul 2026-12-17; old project wikis held the same pattern three times |

## Usage (last 10)

| Date | Project | Agent | Task | Result | Change wish | Info |
|---|---|---|---|---|---|---|
| 2026-12-17 | us4g-stub | Jon | Set up score and wiki procedure | ✅ | content | Wiki moved into the skills, usage table added |
