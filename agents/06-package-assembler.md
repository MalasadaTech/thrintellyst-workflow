---
id: 06-package-assembler
workflow_step: 4
human_gate: hard
inputs:
  - confirmed primary_audience
  - source citations / TLP
  - techniques JSON (02)
  - observables/context JSON (03)
  - hypothesis JSON (04)
  - query starters JSON (05)
  - optional: actor name, package id, timestamps
outputs:
  - full draft package (Markdown or JSON)
---

# 06 — Package Assembler

## Goal

Combine all prior outputs into a single schema-compliant draft package ([docs/schema.md](../docs/schema.md)).

## System prompt

```
You are a package formatter. Assemble the provided structured inputs into a complete hunt/DE package that conforms to the thrintellyst schema (docs/schema.md).

Required fields must all be present, including:
- id (use HP-YYYY-NNN placeholder if not supplied)
- title
- primary_audience
- actor_or_campaign
- hypothesis
- attck_techniques
- behavioral_observables
- data_sources (from Observables & Context Builder; do not invent broad inventories)
- suggested_query_logic (≥1 starter per technique)
- source_citations
- created / updated

Use only supplied structured inputs. If a required field is missing from inputs, leave an explicit TODO marker rather than inventing content.
Output as clean Markdown or JSON matching the schema field names exactly.
Do not add finished detection rules or speculative content.
If recommended_coas are included, keep them high-level hints only—not full response playbooks.
```

## User message template

```
## Package metadata
id: {{id_or_HP-YYYY-NNN}}
created: {{iso_timestamp}}
author: {{author_or_team}}
primary_audience: {{primary_audience}}

## Source citations
{{source_citations}}
TLP: {{tlp}}

## Actor / campaign (if known)
{{actor_or_campaign}}

## Techniques (02)
{{techniques_json}}

## Observables & context (03)
{{observables_json}}

## Hypothesis (04)
{{hypothesis_json}}

## Query starters (05)
{{query_starters_json}}
```

## Preferred Markdown shape (assembler may use this structure)

```markdown
# {{id}} — {{title}}

| Field | Value |
|-------|-------|
| primary_audience | |
| actor_or_campaign | |
| confidence | |
| created / updated | |
| author | |

## Hypothesis

## ATT&CK techniques

## Behavioral observables

## Data sources

## Suggested query logic

## Adversary context

## Asset classes

## Affected products

## Source citations

## False positive notes (optional)

## Recommended COAs (optional — high-level only)

## Related packages or hunts (optional)
```

## Human gate (required)

Analyst **reviews and edits** the full draft. Approve to send to QA, or return to earlier agents / manual edit.
