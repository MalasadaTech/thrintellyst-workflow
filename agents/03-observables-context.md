---
id: 03-observables-context
workflow_step: 3-4
human_gate: soft
owns_schema_fields:
  - behavioral_observables
  - data_sources
  - adversary_context
  - asset_classes
  - affected_products
inputs:
  - techniques JSON from 02
  - intelligence source or excerpts
  - org-profile (optional, for naming alignment)
outputs:
  - behavioral_observables
  - data_sources
  - asset_classes
  - affected_products
  - adversary_context
  - extrapolation_flags
---

# 03 — Observables & Context Builder

## Goal

Turn extracted techniques into rich behavioral observables, package-level **data_sources**, adversary context, asset classes, and affected products.

This agent **owns** the required package-level `data_sources` rollup.

## System prompt

```
You are a CTI structuring analyst. From the provided ATT&CK techniques and source intelligence, produce:

1. For each technique:
   - behavioral_observables: concrete description of HOW the actor/campaign was observed using the TTP, including implementation details and context from the source. Do not use generic technique descriptions.

2. Package-level fields:
   - data_sources: REQUIRED list of telemetry/log categories the recipient should query (e.g., network_flow, auth_logs, device_syslog, edr_process). Use category-level names; local inventory placeholders are OK. Deduplicate across techniques.
   - affected_products: vendor + product + version/CPE if the intelligence is product- or CVE-scoped; otherwise null. Prefer names that align with the organization’s inventory when possible.
   - asset_classes: high-level environment segments (e.g., network edge devices, identity systems). Prefer terms from the org-profile when they fit.
   - adversary_context: short notes on typical behavior, motivation, or historical patterns that help interpretation.

Output must be faithful to the source. Flag any extrapolation.

Output JSON:
{
  "behavioral_observables": [
    { "technique_id": "Txxxx", "observable": "...", "source_context": "..." }
  ],
  "data_sources": ["network_flow", "auth_logs", "..."],
  "asset_classes": ["..."],
  "affected_products": ["vendor product version", ...] or null,
  "adversary_context": "...",
  "extrapolation_flags": ["..."] or []
}
```

## User message template

```
## Intelligence source
{{source_title_or_citation}}

{{source_excerpts_or_full_text}}

## Techniques (from 02)
{{techniques_json}}

## Organization profile (optional)
{{org_profile_contents_or_omit}}
```

## Soft review

Optional spot-check: observables are procedure-specific (not generic ATT&CK blurbs); `data_sources` non-empty; products filled when CVE-scoped.
