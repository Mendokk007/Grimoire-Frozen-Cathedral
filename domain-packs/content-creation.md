---
domain: content-creation
display_name: Content Creation
spell_titles:
  architectus_primus: Content Producer
  aedificator: Draft Writer
  trifecta_exterminatus: Fact-Checker
  iudex_hostilis: Hostile Editor
placeholders:
  DOMAIN_CONTEXT: "Content type + audience (e.g., long-form blog, B2B SaaS audience)"
  VALIDATION_CMD: "Fact-check checklist or review process"
  MCP_TOOLS: "CMS / analytics / SEO tools (optional)"
mcp_required: false
mcp_optional_reason: "Text validation is sufficient; MCP only for CMS/analytics integration"
---

# Domain Pack: Content Creation

## Domain Context

You are creating content: blog posts, newsletters, scripts, social posts,
landing pages, or long-form articles. The primary artifacts are text files
and content drafts.

## Role Titles

| Spell | Domain Title | What they do |
|---|---|---|
| Architectus Primus | **Content Producer** | Plans content structure, angle, audience, outline |
| Aedificator | **Draft Writer** | Writes the draft, revises based on feedback |
| Trifecta Exterminatus | **Fact-Checker** | Validates claims, sources, tone, length |
| Iudex Hostilis | **Hostile Editor** | Reviews draft with rival model, finds weak claims |

## Placeholder Mapping

| Placeholder | Filled with | Example |
|---|---|---|
| `{DOMAIN_CONTEXT}` | Content type + audience | `Long-form blog, B2B SaaS audience` |
| `{VALIDATION_CMD}` | Validation process | `Fact-check checklist + editor review` |
| `{MCP_TOOLS}` | CMS/analytics | `none (text-only)` or `Notion MCP` |
| `{PROJECT_NAME}` | Content project | `Q1 Blog Series` |

## Validation Criteria (Examples)

Rung 2 objective checklist items for content creation:

- `[AUTO]` Every factual claim has a source citation
- `[AUTO]` Length is within 800-1200 words
- `[AUTO]` No unsupported superlatives ("best", "revolutionary")
- `[USER]` Tone matches brand voice
- `[USER]` Opening says what the offer is and who it's for
- `[USER]` Every section has a clear takeaway
- `[USER]` No clichés or robotic phrasing

## Failure Modes to Watch

- Unsupported claims ("studies show" without citation)
- Generic opening that doesn't state the offer
- Tone drift (too formal, too casual)
- Repetitive phrasing
- Missing call-to-action
- Length drift (too short or too long)

## MCP Requirement

**Required: NO.** Validation is text-based:
- Fact-check against source list
- Tone check against brand voice guide
- Length check against word count target
- Structure check against outline

MCP is optional — use it if you need to read from Notion, Google Docs,
or analytics tools.

## Domain-Specific Notes

- **Two-way doors**: draft text, headline variants, outline revisions
- **One-way doors**: publish to CMS, send newsletter, post to social, email to clients
- **Earned skills** live in `/docs/skills/earned-skills.md` (e.g., "How to write a hook that passes tone check")
- **Design doc** lives in `/docs/design/design-doc.md` (content brief + outline)