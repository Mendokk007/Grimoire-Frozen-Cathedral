# 📖 THE GRIMOIRE — FROZEN CATHEDRAL

A spellbook for Orchestrators with AI assistance.
Six spells. Four role chats. One shared memory protocol. Five domain packs.

**Works for any domain:** game development, content creation, data analysis,
business strategy, research.

---

## What This Is

This grimoire contains six "spells" — structured prompts that turn AI chats
into specialized roles. Each spell has a cast trigger, a phase flow, hard rules,
and an exit ritual. Together they form a pipeline:

```
Incipio (orchestrator)
    ↓
Architectus Primus (Architect chat)
    ↓
Aedificator (Builder chat)
    ↓
Trifecta Exterminatus (Test chat)
    ↓
Iudex Hostilis (Judge chat) — optional, recommended after Rung 2
    ↓
(back to Builder or Architect if flaws found)
```

All chats share three "bones" in `/docs/`:
- `/docs/error-log.md` — every failure
- `/docs/judge-log.md` — every Judge criticism
- `/docs/handoff/` — numbered handoff notes between chats

Codex Memoria is the protocol that governs how these bones are read and written.

---

## The Six Spells

| # | Spell | Chat | Mode | Job |
|---|---|---|---|---|
| 1 | **Incipio: Fluzel Cardeneia** | Any (one-shot) | One-shot | Build `/docs/` bones + tell next cast |
| 2 | **Architectus Primus** | Architect | Persistent | Design doc + handoff to Builder |
| 3 | **Aedificator** | Builder | Persistent | Build artifact + handoff to Test |
| 4 | **Trifecta Exterminatus** | Test | Persistent | 3-Rung Ladder + error log + handoff |
| 5 | **Codex Memoria** | Protocol (all chats) | Protocol | Error log + judge log + handoff rules |
| 6 | **Iudex Hostilis** | Judge | One-shot per review | Hostile review + verdict + judge log |

---

## The Five Domain Packs

The Domain Pack tells the spells what domain you're working in. It defines:
- Role titles (what Architect/Builder/Test/Judge are called)
- Validation criteria (what "passes" means)
- Placeholder values (`{DOMAIN_CONTEXT}`, `{VALIDATION_CMD}`, `{MCP_TOOLS}`)
- Failure modes to watch
- Whether MCP is required

| Domain Pack | Role Titles (Architect / Builder / Test / Judge) |
|---|---|
| `game-dev` | System Architect / Code Builder / Ladder Tester / Hostile Code Judge |
| `content-creation` | Content Producer / Draft Writer / Fact-Checker / Hostile Editor |
| `data-analysis` | Analysis Lead / Data Engineer / Statistical Validator / Peer Critic |
| `business-strategy` | Strategy Architect / Execution Builder / Risk Tester / Red Team Critic |
| `research` | Research Director / Experiment Builder / Peer Reviewer / Hostile Reviewer |

---

## Cast Order (First Cycle)

1. **Cast Incipio** (any chat, one-shot) → creates `/docs/` bones, tells you next cast
2. **Cast Architectus Primus** (Architect chat) → design doc + handoff to Builder
3. **Cast Aedificator** (Builder chat) → build artifact + handoff to Test
4. **Cast Trifecta Exterminatus** (Test chat) → run Rung 1 → 2 → 3
5. **Cast Iudex Hostilis** (Judge chat) → hostile review (recommended after Rung 2 passes)
6. **Cast Incipio again** → read state, tell you next cast

---

## Cast Order (Subsequent Cycles)

1. **Cast Incipio** → read state, tell you next cast
2. Cast the recommended spell in the recommended chat
3. Repeat until shipped

---

## How to Use a Spell

1. Open the spell's `.md` file in `spells/`
2. Copy the entire content
3. Paste it into the target chat's system prompt or first message
4. Type the cast trigger line from `triggers/cast-lines.md`
5. Fill in the placeholders ({DOMAIN_PACK}, {DOMAIN_CONTEXT}, {PROJECT_NAME}, etc.)
6. Follow the spell's Phase 0 flow

---

## How to Use a Domain Pack

1. Open the domain pack's `.md` file in `domain-packs/`
2. Copy the entire content
3. When you cast a spell, paste the domain pack content after the spell content
4. The spell's Phase 0.2 will read the domain pack and extract role titles, validation criteria, etc.

**Or**, if your AI tool can read repo files (Cursor, Claude Code), point it at
`domain-packs/{DOMAIN_PACK}.md` directly.

---

## The Shared Bones

All chats read and write to `/docs/` in your project:

```
/docs/
  ├─ index.md              # Master index
  ├─ error-log.md          # Every failure (append-only)
  ├─ judge-log.md          # Every Judge criticism (append-only)
  ├─ handoff/
  │   ├─ index.md          # Handoff table
  │   ├─ 001-architect-to-builder.md
  │   ├─ 002-builder-to-test.md
  │   └─ ...
  ├─ design/
  │   ├─ index.md
  │   └─ design-doc.md     # Architect's output
  └─ skills/
      ├─ index.md
      └─ earned-skills.md  # Test chat's earned skills (Rung 2)
```

---

## The 100-Line Cap

Every handoff note is ≤100 lines. Self-checked by the spell, optionally
enforced by a git hook. See Codex Memoria Part 3.

---

## The Two-Way / One-Way Door Rule

Before any AI action, classify the task:
- **Two-way door** (reversible): AI may draft and self-verify
- **One-way door** (irreversible): AI drafts only; user executes

See Trifecta Exterminatus Phase 0.6 and Rung 3.

---

## The Model Family Rule

The Judge must be a DIFFERENT model family than the artifact's author.
Model A builds, Model B judges. Same family = self-review bias.

See Iudex Hostilis Phase 0.3.

---

## MCP: Optional Enhancement

MCP gives the Test chat "eyes" (scene tree, console, properties). It is:
- **Required** for game-dev (Trifecta Exterminatus needs engine perception)
- **Optional** for content-creation, data-analysis, business-strategy, research

If MCP is not required, the Test chat falls back to `[AUTO]` and `[USER]`
checklist items. See each Domain Pack's `mcp_required` field.

---

## Repo Structure

```
Grimoire-Frozen-Cathedral/
├── README.md                          # This file
├── CHANGELOG.md                       # Version history
├── triggers/
│   └── cast-lines.md                  # All cast trigger lines
├── spells/
│   ├── 01-incipio-fluzel-cardeneia.md
│   ├── 02-architectus-primus.md
│   ├── 03-aedificator.md
│   ├── 04-trifecta-exterminatus.md
│   ├── 05-codex-memoria.md
│   └── 06-iudex-hostilis.md
└── domain-packs/
    ├── game-dev.md
    ├── content-creation.md
    ├── data-analysis.md
    ├── business-strategy.md
    └── research.md
```

---

## Version

Current: v2.0 (Omni Edition)
See `CHANGELOG.md` for history.
