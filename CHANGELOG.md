# 📜 CHANGELOG

All notable changes to the Grimoire.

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