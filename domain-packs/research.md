---
domain: research
display_name: Research
spell_titles:
  architectus_primus: Research Director
  aedificator: Experiment Builder
  trifecta_exterminatus: Peer Reviewer
  iudex_hostilis: Hostile Reviewer
placeholders:
  DOMAIN_CONTEXT: "Research field + question (e.g., ML, retrieval-augmented generation)"
  VALIDATION_CMD: "Reproducibility check or peer-review checklist"
  MCP_TOOLS: "Literature DB / experiment tools (optional)"
mcp_required: false
mcp_optional_reason: "Research validation is text-based; MCP only for literature DB access"
---

# Domain Pack: Research

## Domain Context

You are conducting research: literature review, hypothesis testing,
experiment design, paper writing, or replication studies. The primary
artifacts are research questions, methodology, experiments, and papers.

## Role Titles

| Spell | Domain Title | What they do |
|---|---|---|
| Architectus Primus | **Research Director** | Defines the research question, hypotheses, methodology |
| Aedificator | **Experiment Builder** | Designs experiments, writes code, collects data |
| Trifecta Exterminatus | **Peer Reviewer** | Checks methodology, reproducibility, validity |
| Iudex Hostilis | **Hostile Reviewer** | Reviews with rival model, finds weak claims |

## Placeholder Mapping

| Placeholder | Filled with | Example |
|---|---|---|
| `{DOMAIN_CONTEXT}` | Field + question | `ML, retrieval-augmented generation` |
| `{VALIDATION_CMD}` | Reproducibility check | `Re-run experiment + peer-review checklist` |
| `{MCP_TOOLS}` | Literature DB | `none` or `arXiv MCP` |
| `{PROJECT_NAME}` | Research project | `RAG Benchmark Study` |

## Validation Criteria (Examples)

Rung 2 objective checklist items for research:

- `[AUTO]` Hypotheses are falsifiable
- `[AUTO]` Experiment has control group
- `[AUTO]` Results are reproducible (same seed → same output)
- `[AUTO]` Statistical test appropriate for data type
- `[AUTO]` Sample size justified (power analysis)
- `[USER]` Literature review covers prior work
- `[USER]` Limitations section is honest
- `[USER]` Claims match evidence strength

## Failure Modes to Watch

- Unfalsifiable hypotheses
- Missing control group
- P-hacking (multiple comparisons)
- Overclaiming (correlation → causation)
- Non-reproducible results
- Cherry-picked examples
- Missing limitations section

## MCP Requirement

**Required: NO.** Validation is text-based:
- Reproducibility check (re-run experiment)
- Peer-review checklist
- Statistical validity check
- Literature coverage check

MCP is optional — use it if you need to read from arXiv, PubMed,
or experiment tracking tools.

## Domain-Specific Notes

- **Two-way doors**: draft experiments, exploratory analysis, paper drafts
- **One-way doors**: submit to journal, publish preprint, submit to conference, share data publicly
- **Earned skills** live in `/docs/skills/earned-skills.md` (e.g., "How to design an ablation study that survives peer review")
- **Design doc** lives in `/docs/design/design-doc.md` (research plan + methodology)