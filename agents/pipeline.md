# Agent pipeline

## Sequence

```
Source + org-profile.md
        ↓
1. Relevance Classifier  →  [HARD GATE: accept / override / reject]
        ↓ (if produce_package = true)
2. TTP Extractor
        ↓
3. Observables & Context Builder  →  data_sources + observables + context
        ↓
4. Hypothesis Drafter     5. Query Starter Generator (SHORT)   ← can run in parallel
        ↓______________________↓
6. Sigma Generator  →  sigma/*.yml + sigma/README.md + sigma_artifacts index
        ↓
7. Package Assembler  →  lean HP-*.md (Sigma index only)  [HARD GATE]
        ↓
8. QA Checker  →  package + sigma/ checklist  [HARD GATE]
        ↓
   Final release → examples/<case>/HP-YYYY-NNN.md + examples/<case>/sigma/
```

## Data passed between steps

| From → To | What to pass |
|-----------|--------------|
| Human → 01 Relevance | Full source (or key excerpts) + current org-profile |
| 01 → 02 TTP Extractor | Source + **confirmed** audience decision (after human gate) |
| 02 → 03 Observables | Source + techniques JSON |
| 03 → 04 / 05 | Source + techniques + observables JSON (**including data_sources**) |
| 02–05 → 06 Sigma | Techniques + observables + optional short starters + citation |
| All prior → 07 Assembler | Structured JSON + **sigma_artifacts** (paths only) + confirm `sigma/` files exist |
| 07 → 08 QA | Draft package **and** `sigma/` listing |
| 08 → Human | Pass/fail + gap list |

Prefer excerpts over full long reports after step 01 when possible.

## Suggested example folder layout (after a run)

```text
examples/<case-id>/
  00-source.md
  01-relevance.json
  02-ttps.json
  03-observables.json
  04-hypothesis.json
  05-query-starters.json
  06-sigma-artifacts.json    # index JSON from Sigma generator
  07-package.draft.md       # optional: pre-human-edit draft
  08-qa.json
  HP-YYYY-NNN.md            # final package (lean; Sigma index only)
  sigma/
    README.md
    Txxxx.xxx_short_slug.yml
    ...
```
