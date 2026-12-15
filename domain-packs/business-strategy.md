---
domain: business-strategy
display_name: Business Strategy
spell_titles:
  architectus_primus: Strategy Architect
  aedificator: Execution Builder
  trifecta_exterminatus: Risk Tester
  iudex_hostilis: Red Team Critic
placeholders:
  DOMAIN_CONTEXT: "Business context + goal (e.g., SaaS pricing, enterprise market)"
  VALIDATION_CMD: "Financial model check or risk assessment"
  MCP_TOOLS: "CRM / financial tools (optional)"
mcp_required: false
mcp_optional_reason: "Strategy validation is text-based; MCP only for CRM/financial data"
---

# Domain Pack: Business Strategy

## Domain Context

You are developing business strategy: pricing models, market entry plans,
positioning, go-to-market strategy, or operational plans. The primary
artifacts are strategy documents, financial models, and risk assessments.

## Role Titles

| Spell | Domain Title | What they do |
|---|---|---|
| Architectus Primus | **Strategy Architect** | Defines the strategic question, options, constraints |
| Aedificator | **Execution Builder** | Builds the plan, financial model, GTM timeline |
| Trifecta Exterminatus | **Risk Tester** | Stress-tests assumptions, identifies risks, validates |
| Iudex Hostilis | **Red Team Critic** | Attacks the strategy with rival model |

## Placeholder Mapping

| Placeholder | Filled with | Example |
|---|---|---|
| `{DOMAIN_CONTEXT}` | Business context + goal | `SaaS pricing, enterprise market` |
| `{VALIDATION_CMD}` | Financial/risk check | `Stress-test assumptions + risk assessment` |
| `{MCP_TOOLS}` | CRM/financial | `none` or `HubSpot MCP` |
| `{PROJECT_NAME}` | Strategy project | `Enterprise Pricing Strategy` |

## Validation Criteria (Examples)

Rung 2 objective checklist items for business strategy:

- `[AUTO]` Every assumption has a stated source or rationale
- `[AUTO]` Financial model has sensitivity analysis
- `[AUTO]` Risk register has ≥5 risks with mitigation
- `[AUTO]` Market size estimate has bottom-up + top-down
- `[USER]` Strategy aligns with company resources
- `[USER]` Competitive response considered
- `[USER]` Timing rationale is clear

## Failure Modes to Watch

- Assumptions stated without evidence
- Market size inflated (top-down only)
- Competitive response ignored
- Resource constraints ignored
- "Strategy tax" (cost of implementing the strategy)
- Anchoring on one option

## MCP Requirement

**Required: NO.** Validation is text-based:
- Assumption audit
- Financial model stress test
- Risk assessment
- Competitive response analysis

MCP is optional — use it if you need to read from CRM, financial
systems, or market data APIs.

## Domain-Specific Notes

- **Two-way doors**: draft strategy docs, scenario models, option analyses
- **One-way doors**: communicate strategy to board, change pricing, sign contracts, hire against strategy
- **Earned skills** live in `/docs/skills/earned-skills.md` (e.g., "How to build a pricing model that survives red-team review")
- **Design doc** lives in `/docs/design/design-doc.md` (strategy brief + options)