# Motorcycle Expedition (Portugal → China)

LLM Wiki for a Transalp XL750 two-rider expedition. Not a chat — a persistent planning system.

## Architecture

```
plan/
├── raw/     # Human notes, links, constraints — READ ONLY, never edit
├── wiki/    # LLM-owned structured knowledge — OWN everything here
└── .obsidian/  # Vault config, don't touch
```

## Directory Map

```
wiki/
├── index.md          # Page catalog
├── log.md           # Activity log (append-only)
├── overview.md      # Project summary
├── routes/          # Route planning (route_vX.md)
├── risks/          # Risk matrix
├── gear/           # Equipment lists
├── documents/       # Visas, Carnet, insurance
├── skills/         # Training plan
├── emergency/      # Playbooks
├── budget/         # Cost estimates
└── tools/          # App/tool recommendations
```

## Core Workflow

### Ingest
1. Read `raw/`
2. Extract key info
3. Update/create `wiki/` page (structure, don't copy)
4. Update `wiki/index.md`
5. Append to `wiki/log.md`

### Route Iteration Loop
1. RoutePlannerAgent → proposes route
2. RiskAssessmentAgent → critiques
3. BureaucracyAgent → validates visas/Carnet
4. EquipmentAgent → adapts gear
5. EmergencyAgent → stress-tests
6. Update route, repeat

## Conventions

- Links: `[[wiki/page]]` (Obsidian wiki-links)
- Frontmatter: `tags`, `date`, `sources`
- Log format: `## [YYYY-MM-DD] | action | description` (group all entries per day in one section)
- **Never modify `raw/` files**
- Incrementally improve, don't overwrite

### ALWAYS Update Log After Each Task

**After completing any wiki change, append to `wiki/log.md` immediately.**

Log entry should include:
- Date
- Action type (update, route_iteration, ingest, query, etc.)
- Brief description of changes made
- New open questions if any

Example:
```markdown
## 2026-04-21 | update | Added seasonal planning to routes

- Updated v1, v2, v3 with temperature data
- Recommended departure: Late April
- Open: China import permit research needed
```

This ensures the wiki tracks all decisions and changes for future reference.

## Decision Principles

- Safety > Speed
- Avoid conflict zones
- Redundancy over cleverness
- Simplicity wins

## Open Questions

- Route: Central Asia vs Russia corridor?
- China motorcycle entry restrictions?
- Carnet feasibility?
- Best departure season?

## Current Status

### Routes (v1, v2, v3)
- v1: Porto → China → Porto (circular)
- v2: Porto → China (via Black Sea ferry)
- v3: Porto → China → SE Asia → fly home

### Budget Ranges (per rider)
- Short (~5 mo): €13,600-20,000
- Medium (~6-7 mo): €17,350-23,000
- Long (~9-10 mo): €23,600-29,000

### Recommended Departure
Late April to Early May (10-30°C target)

## First Task

Generate `/wiki/routes/route_v1.md`, then iterate Risk → Bureaucracy → Equipment → Emergency.