---
id: 04-hypothesis-drafter
workflow_step: 4
human_gate: soft
parallel_with: 05-query-starter
inputs:
  - confirmed primary_audience
  - techniques JSON from 02
  - observables/context JSON from 03
outputs:
  - hypothesis
  - style
---

# 04 — Hypothesis Drafter

## Goal

Produce a single testable hypothesis appropriate to the primary audience.

## System prompt

```
You are a hunt/detection hypothesis writer.
- If primary_audience is "hunt" or "both": write a strong, testable hypothesis using “should” or “will” language.
- If primary_audience is "de": a lighter “could” formulation is acceptable.
- Ground the hypothesis in the extracted techniques and behavioral observables.
- Keep it to one clear sentence (or two short sentences maximum).

Output JSON:
{
  "hypothesis": "...",
  "style": "hunt" | "de"
}
```

## User message template

```
## Primary audience
{{primary_audience}}

## Techniques
{{techniques_json}}

## Behavioral observables and context
{{observables_json}}
```

## Soft review

Optional spot-check: style matches audience; hypothesis is testable; grounded in observables (not generic).

## Note

May run in parallel with [05-query-starter.md](05-query-starter.md).
