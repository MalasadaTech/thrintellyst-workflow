# Agents

Runnable, model-agnostic agent prompts for the CTI → hunt package **+ Sigma sidecar** pipeline.

**Design authority:** [docs/prompts-and-agents.md](../docs/prompts-and-agents.md), [docs/schema.md](../docs/schema.md), [docs/workflow.md](../docs/workflow.md).  
If an agent file and the docs diverge, **update the docs first**, then sync the agent file.

## Agents (order)

| # | File | Hard gate? |
|---|------|------------|
| 1 | [01-relevance-classifier.md](01-relevance-classifier.md) | **Yes** — accept / override / reject |
| 2 | [02-ttp-extractor.md](02-ttp-extractor.md) | Soft |
| 3 | [03-observables-context.md](03-observables-context.md) | Soft |
| 4 | [04-hypothesis-drafter.md](04-hypothesis-drafter.md) | Soft (parallel with 05) |
| 5 | [05-query-starter.md](05-query-starter.md) | Soft (parallel with 04) — **short** starters for the package |
| 6 | [06-sigma-generator.md](06-sigma-generator.md) | Soft — full Sigma candidates → `sigma/` |
| 7 | [07-package-assembler.md](07-package-assembler.md) | **Yes** — review / edit draft package (index Sigma only) |
| 8 | [08-qa-checker.md](08-qa-checker.md) | **Yes** — approve package + `sigma/` |

Pipeline diagram and data flow: [pipeline.md](pipeline.md).

## How to run (manual / chat)

1. Fill or copy [docs/org-profile.md](../docs/org-profile.md) for your environment (do not commit real sensitive inventories if unwanted).
2. Open agent `01`, paste the **System prompt**, then fill the **User message template** with your CTI source + org-profile.
3. Save the model output (JSON) for the next step.
4. At each **hard gate**, stop for human decision before continuing.
5. After agent `06`, write files under `sigma/` (rules + README index).
6. After QA passes and you approve, save the final package as `examples/<case-id>/HP-YYYY-NNN.md` **with sibling** `sigma/`. See [examples/README.md](../examples/README.md).

## Rules (all agents)

- Structured output only as specified; map to [schema](../docs/schema.md) fields.
- Short query starters in the package; **full Sigma in the sidecar**—do not bloat package Markdown with YAML dumps.
- No finished **production** detection rules; no hunt execution.
- Prefer source fidelity; flag uncertainty and extrapolation.
- Humans own relevance, quality, and handoff.
