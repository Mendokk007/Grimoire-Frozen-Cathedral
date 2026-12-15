---
domain: game-dev
display_name: Game Development
spell_titles:
  architectus_primus: System Architect
  aedificator: Code Builder
  trifecta_exterminatus: Ladder Tester
  iudex_hostilis: Hostile Code Judge
placeholders:
  DOMAIN_CONTEXT: "Game engine + project name (e.g., Godot 4.4, Unity 6)"
  VALIDATION_CMD: "Engine check command (e.g., godot --headless --check-only)"
  MCP_TOOLS: "Engine MCP server (e.g., godot-editor-mcp)"
mcp_required: true
mcp_optional_reason: "Trifecta Exterminatus needs scene tree + console perception"
---

# Domain Pack: Game Development

## Domain Context

You are building a game. The project has a game engine, source code,
scenes, assets, and a build/test pipeline. The primary artifacts are
code files, scene files, and asset files.

## Role Titles

| Spell | Domain Title | What they do |
|---|---|---|
| Architectus Primus | **System Architect** | Designs game systems, writes design docs, produces handoffs |
| Aedificator | **Code Builder** | Implements systems in engine code, produces handoffs |
| Trifecta Exterminatus | **Ladder Tester** | Runs 3-Rung Ladder with MCP perception, writes error logs |
| Iudex Hostilis | **Hostile Code Judge** | Reviews code/design with rival model, writes verdicts |

## Placeholder Mapping

| Placeholder | Filled with | Example |
|---|---|---|
| `{DOMAIN_CONTEXT}` | Engine + project | `Godot 4.4, project "Dungeon Crawler"` |
| `{VALIDATION_CMD}` | Engine check | `godot --headless --check-only` |
| `{MCP_TOOLS}` | Engine MCP | `godot-editor-mcp` |
| `{PROJECT_NAME}` | Project name | `Dungeon Crawler` |

## Validation Criteria (Examples)

Rung 2 objective checklist items for game dev:

- `[MCP]` Enemy exits Chase state within 5s (query scene tree)
- `[MCP]` Console has zero errors after run (read console logs)
- `[MCP]` velocity property is non-zero during chase (read node properties)
- `[USER]` Enemy movement feels right visually
- `[AUTO]` Script parses under `{VALIDATION_CMD}`
- `[AUTO]` No hardcoded magic numbers (read from stats resource)

## Failure Modes to Watch

- API doesn't exist in this engine version
- Hardcoded values instead of reading from resources
- State machine never exits a state
- Null reference on player/global singleton
- Deprecated API usage
- Scene tree corruption after edit

## MCP Requirement

**Required: YES.** Trifecta Exterminatus needs MCP to:
- Read scene tree (node states)
- Read console logs (errors/warnings)
- Read node/component properties
- Read runtime state (if available)

Without MCP, the ladder falls back to verbal reports — less precise but still functional.

## Domain-Specific Notes

- **Two-way doors**: draft code on local branch, placeholder text, balance spreadsheets
- **One-way doors**: deploy to Steam/itch.io, save-file schema changes, force-push to main, patch notes to community
- **Earned skills** live in `/docs/skills/earned-skills.md`
- **Design doc** lives in `/docs/design/design-doc.md`