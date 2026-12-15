# 📜 CHANGELOG

All notable changes to the Grimoire.

---

## [v2.0] — 2026-01-20 — Omni Edition

### Added
- **5 Domain Packs** in `domain-packs/`:
  - `game-dev.md` — Game Development
  - `content-creation.md` — Content Creation
  - `data-analysis.md` — Data Analysis
  - `business-strategy.md` — Business Strategy
  - `research.md` — Research
- **Domain Pack format**: Markdown + YAML frontmatter (role titles, placeholders,
  MCP requirement)
- **Domain role titles**: each spell now uses the Domain Pack's role title
  (e.g., "System Architect" in game-dev, "Content Producer" in content-creation)
- **Domain validation criteria**: each Domain Pack defines binary `[AUTO]` /
  `[MCP]` / `[USER]` checklist items

### Changed
- **All 6 spells parameterized**:
  - `{ENGINE}` → `{DOMAIN_CONTEXT}`
  - `{TEST_CMD}` → `{VALIDATION_CMD}`
  - `{MCP_SERVER}` → `{MCP_TOOLS}`
  - Added `{DOMAIN_PACK}` placeholder
- **All 6 spells read the Domain Pack first** (Phase 0.2)
- **Incipio: Fluzel Cardeneia** → v2.0 (Omni Edition)
- **Architectus Primus** → v2.0 (Omni Edition)
- **Aedificator** → v2.0 (Omni Edition)
- **Trifecta Exterminatus** → v2.2 (Omni Edition)
- **Codex Memoria** → v2.0 (Omni Edition)
- **Iudex Hostilis** → v2.0 (Omni Edition)
- **Terminology**: "game code" → "artifact", "in-engine" → "validation",
  "console error" → "error output"
- **MCP is now conditional**: required only if the Domain Pack says so.
  If not required, Trifecta Exterminatus falls back to `[AUTO]` + `[USER]`
  checklist items.

### Unchanged
- Core 3-Rung Ladder logic (Rung 1 → 2 → 3)
- Handoff note structure (≤100 lines, self-checked)
- Error log + judge log append-only protocol
- Model family rule (Judge must be different family)
- Two-way / one-way door rule
- Hard Rules (each spell now has one extra: "always read Domain Pack first")

---

## [v1.1] — 2026-01-19 — Judge-Aware Edition

### Added
- **New spell: Iudex Hostilis** (Hostile Judge Spell) — dedicated Judge chat,
  rival model family review, structured verdict table, judge-log writer
- **New shared bone: `/docs/judge-log.md`** — canonical record of every
  Judge criticism
- **Judge checkpoint** in Trifecta Exterminatus Rung 2 — recommends casting
  Iudex Hostilis after checklist passes 3/3
- **Judge rows** in Incipio's next-cast table (4 new rows)
- **Judge log protocol** in Codex Memoria (Part 5 + Part 6)
- **Judge directions** in handoff archive (architect-to-judge, judge-to-builder,
  judge-to-architect, judge-to-test)
- **Bidirectional links** between judge-log and error-log for real flaws

### Changed
- Incipio: Fluzel Cardeneia → v1.1 (adds `/docs/judge-log.md`, Judge rows)
- Trifecta Exterminatus → v2.1 (adds Judge checkpoint after Rung 2)
- Codex Memoria → v1.1 (adds Judge Log Protocol + Judge Log Index)

### Unchanged
- Architectus Primus → v1.0
- Aedificator → v1.0
- Iudex Hostilis → v1.0 (new)

---

## [v1.0] — 2026-01-15 — Initial Spellbook

### Added
- **Incipio: Fluzel Cardeneia** — Omni Starter / Orchestrator
- **Architectus Primus** — Architect Spell
- **Aedificator** — Builder Spell
- **Trifecta Exterminatus** — Tester Spell (3-Rung Ladder + MCP)
- **Codex Memoria** — Shared Error Log + Handoff Archive protocol

### Shared Bones
- `/docs/index.md`
- `/docs/error-log.md`
- `/docs/handoff/`
- `/docs/design/`
- `/docs/skills/`

### Conventions
- Handoff notes ≤100 lines, self-checked
- Error log append-only, sequential IDs (E-001, E-002, ...)
- Handoff archive numbered (001, 002, ...), never overwritten
- All chats read `/docs/` at cast time, never assume cross-chat context