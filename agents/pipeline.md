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
4. Hypothesis Drafter     5. Query Starter Generator   ← can run in parallel
        ↓______________________↓
6. Package Assembler  →  [HARD GATE: review / edit draft]
        ↓
7. QA Checker  →  [HARD GATE: approve / revise]
        ↓
   Final package → examples/<case>/HP-YYYY-NNN.md
```

## Data passed between steps

| From → To | What to pass |
|-----------|--------------|
| Human → 01 Relevance | Full source (or key excerpts) + current org-profile |
| 01 → 02 TTP Extractor | Source + **confirmed** audience decision (after human gate) |
| 02 → 03 Observables | Source + techniques JSON |
| 03 → 04 / 05 | Source + techniques + observables JSON (**including data_sources**) |
| All prior → 06 Assembler | Every structured JSON + source citations + primary_audience |
| 06 → 07 QA | Full draft package |
| 07 → Human | Pass/fail + gap list |

Prefer excerpts over full long reports after step 01 when possible.

## Suggested example folder layout (after a run)

```text
examples/<case-id>/
  00-source.md              # citation, TLP, excerpts or link
  01-relevance.json
  02-ttps.json
  03-observables.json
  04-hypothesis.json
  05-query-starters.json
  06-package.draft.md
  07-qa.json
  HP-YYYY-NNN.md            # final package after human approval
```
