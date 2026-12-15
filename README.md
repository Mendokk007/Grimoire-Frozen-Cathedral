# 📖 THE GRIMOIRE

A spellbook for solo indie game development with AI assistance.
Six spells. Four role chats. One shared memory protocol.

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
| 3 | **Aedificator** | Builder | Persistent | Build code + handoff to Test |
| 4 | **Trifecta Exterminatus** | Test | Persistent | 3-Rung Ladder + error log + handoff |
| 5 | **Codex Memoria** | Protocol (all chats) | Protocol | Error log + judge log + handoff rules |
| 6 | **Iudex Hostilis** | Judge | One-shot per review | Hostile review + verdict + judge log |

---

## Cast Order (First Cycle)

1. **Cast Incipio** (any chat, one-shot) → creates `/docs/` bones, tells you next cast
2. **Cast Architectus Primus** (Architect chat) → design doc + handoff to Builder
3. **Cast Aedificator** (Builder chat) → build code + handoff to Test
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
5. Fill in the placeholders ({ENGINE}, {PROJECT_NAME}, etc.)
6. Follow the spell's Phase 0 flow

---

## The Shared Bones

All chats read and write to `/docs/` in your game project:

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

See Trifecta Exterminatus Phase 0.5 and Rung 3.

---

## The Model Family Rule

The Judge must be a DIFFERENT model family than the draft's author.
Model A builds, Model B judges. Same family = self-review bias.

See Iudex Hostilis Phase 0.2.

---

## Version

Current: v1.1 (Judge-Aware Edition)
See `CHANGELOG.md` for history.