# 🪄 CAST TRIGGER LINES

Copy-paste the relevant trigger line into the target chat after loading the spell.

**Always include `DOMAIN_PACK` — the spell needs it to read the Domain Pack.**

---

## Available Domain Packs

| Domain Pack | File |
|---|---|
| `game-dev` | `domain-packs/game-dev.md` |
| `content-creation` | `domain-packs/content-creation.md` |
| `data-analysis` | `domain-packs/data-analysis.md` |
| `business-strategy` | `domain-packs/business-strategy.md` |
| `research` | `domain-packs/research.md` |

---

## Incipio: Fluzel Cardeneia

```
Cast Incipio: Fluzel Cardeneia.
Project: {PROJECT_NAME}
Domain pack: {DOMAIN_PACK}
Domain context: {DOMAIN_CONTEXT}
Validation command: {VALIDATION_CMD}
MCP tools: {MCP_TOOLS}
```

---

## Architectus Primus

```
Cast Architectus Primus.
Project: {PROJECT_NAME}
Domain pack: {DOMAIN_PACK}
Domain context: {DOMAIN_CONTEXT}
```

---

## Aedificator

```
Cast Aedificator.
Project: {PROJECT_NAME}
Domain pack: {DOMAIN_PACK}
Domain context: {DOMAIN_CONTEXT}
Validation command: {VALIDATION_CMD}
MCP tools: {MCP_TOOLS}
```

---

## Trifecta Exterminatus

```
Cast Trifecta Exterminatus.
Project: {PROJECT_NAME}
Domain pack: {DOMAIN_PACK}
Domain context: {DOMAIN_CONTEXT}
Validation command: {VALIDATION_CMD}
MCP tools: {MCP_TOOLS}
```

---

## Iudex Hostilis

```
Cast Iudex Hostilis.
Project: {PROJECT_NAME}
Domain pack: {DOMAIN_PACK}
Judge model: {JUDGE_MODEL}
Draft model: {DRAFT_MODEL}
```

---

## Codex Memoria

```
Cast Codex Memoria.
Project: {PROJECT_NAME}
Domain pack: {DOMAIN_PACK}
```

**Note: Codex Memoria is cast by Incipio at project setup. You don't need to cast it manually unless re-establishing the protocol.**

---

## Universal Exit

For any persistent spell (Architectus Primus, Aedificator, Trifecta Exterminatus):

```
EXIT SPELL
```

---

## Placeholder Reference

| Placeholder | What to fill | Example (game-dev) | Example (content-creation) |
|---|---|---|---|
| `{PROJECT_NAME}` | Project name | `Dungeon Crawler` | `Q1 Blog Series` |
| `{DOMAIN_PACK}` | Domain pack name | `game-dev` | `content-creation` |
| `{DOMAIN_CONTEXT}` | Domain-specific context | `Godot 4.4, top-down roguelike` | `Long-form blog, B2B SaaS audience` |
| `{VALIDATION_CMD}` | How to validate | `godot --headless --check-only` | `fact-check checklist + editor review` |
| `{MCP_TOOLS}` | MCP tools available | `godot-editor-mcp` | `none (text-only)` |
| `{JUDGE_MODEL}` | Judge's model family | `GPT-4` | `GPT-4` |
| `{DRAFT_MODEL}` | Draft's model family | `Claude` | `Claude` |