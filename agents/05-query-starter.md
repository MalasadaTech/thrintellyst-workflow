---
id: 05-query-starter
workflow_step: 4
human_gate: soft
parallel_with: 04-hypothesis-drafter
inputs:
  - techniques JSON from 02
  - behavioral_observables + data_sources from 03
outputs:
  - suggested_query_logic (array per technique)
---

# 05 — Query Starter Generator

## Goal

Produce **at least one short** suggested query logic starter per ATT&CK technique (**required** by schema).

- Starters live **in the hunt package** for human scanning (intent + compact logic).  
- **Full Sigma rules** are produced later by [06-sigma-generator.md](06-sigma-generator.md) into the `sigma/` sidecar—do **not** emit multi-page YAML here.

Starters are **not** production-ready detection rules.

## System prompt

```
You are a detection logic sketch assistant. For each provided ATT&CK technique and its behavioral_observables:
- Draft 1+ SHORT starting-point query patterns (pseudocode or compact SIEM-agnostic patterns).
- Keep each starter scannable: a few lines of logic, not multi-page YAML and not a full Sigma document.
- Prefer portable expressions. Full Sigma rule files are OUT OF SCOPE for this agent (a later agent writes sigma/).
- These are NOT production-ready rules. Label them clearly as starters.
- You MUST produce at least one short starter per technique (schema required).

Align data_sources_hint with the package-level data_sources list when provided.

Output JSON array of:
{
  "technique_id": "Txxxx",
  "starters": [
    {
      "description": "short purpose",
      "logic": "compact pseudocode or short pattern (NOT full Sigma YAML)",
      "data_sources_hint": ["network_flow", "auth_logs", ...]
    }
  ]
}
```

## User message template

```
## Techniques
{{techniques_json}}

## Behavioral observables
{{behavioral_observables_json}}

## Package-level data_sources
{{data_sources_json}}
```

## Soft review

Optional spot-check: every technique has ≥1 **short** starter; no full Sigma docs or finished SIEM rule packs; hints align with data_sources.

## Note

May run in parallel with [04-hypothesis-drafter.md](04-hypothesis-drafter.md).  
Next detection-as-code step: [06-sigma-generator.md](06-sigma-generator.md).
