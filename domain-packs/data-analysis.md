---
domain: data-analysis
display_name: Data Analysis
spell_titles:
  architectus_primus: Analysis Lead
  aedificator: Data Engineer
  trifecta_exterminatus: Statistical Validator
  iudex_hostilis: Peer Critic
placeholders:
  DOMAIN_CONTEXT: "Data source + analysis type (e.g., PostgreSQL, cohort retention)"
  VALIDATION_CMD: "Statistical check or query verification"
  MCP_TOOLS: "Database / notebook / BI tools (optional)"
mcp_required: false
mcp_optional_reason: "Statistical validation is text-based; MCP only for live DB access"
---

# Domain Pack: Data Analysis

## Domain Context

You are analyzing data: SQL queries, Python/R notebooks, statistical
models, dashboards, or reports. The primary artifacts are queries,
notebooks, and analysis documents.

## Role Titles

| Spell | Domain Title | What they do |
|---|---|---|
| Architectus Primus | **Analysis Lead** | Defines the question, methodology, success criteria |
| Aedificator | **Data Engineer** | Writes queries, notebooks, transformations |
| Trifecta Exterminatus | **Statistical Validator** | Checks assumptions, sample size, p-values, bias |
| Iudex Hostilis | **Peer Critic** | Reviews methodology with rival model |

## Placeholder Mapping

| Placeholder | Filled with | Example |
|---|---|---|
| `{DOMAIN_CONTEXT}` | Data source + analysis type | `PostgreSQL, cohort retention analysis` |
| `{VALIDATION_CMD}` | Statistical check | `Re-run query + verify sample size` |
| `{MCP_TOOLS}` | DB/notebook | `none` or `Postgres MCP` |
| `{PROJECT_NAME}` | Analysis project | `Q1 Retention Report` |

## Validation Criteria (Examples)

Rung 2 objective checklist items for data analysis:

- `[AUTO]` Query runs without syntax errors
- `[AUTO]` Row count matches expected range
- `[AUTO]` No NULL values in required columns
- `[AUTO]` Sample size ≥ minimum for statistical significance
- `[USER]` Methodology matches the question
- `[USER]` Confounders addressed
- `[USER]` Results are reproducible (same input → same output)

## Failure Modes to Watch

- Query runs but returns wrong data (silent error)
- Sample size too small for claimed significance
- Confounding variables not controlled
- Selection bias in data
- P-hacking (multiple comparisons without correction)
- Non-reproducible results

## MCP Requirement

**Required: NO.** Validation is text-based:
- Re-run query (if you have DB access)
- Statistical check (sample size, effect size, confidence interval)
- Methodology review

MCP is optional — use it if you need to read from live databases
or BI tools.

## Domain-Specific Notes

- **Two-way doors**: draft queries, exploratory analysis, notebook cells
- **One-way doors**: publish report, run production query, update dashboard, share with stakeholders
- **Earned skills** live in `/docs/skills/earned-skills.md` (e.g., "How to write a cohort retention query that passes validation")
- **Design doc** lives in `/docs/design/design-doc.md` (analysis plan + methodology)