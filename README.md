# thrintellyst-workflow

A conceptual repository for documenting—and eventually automating with prompts and agents—the steps a **cyber threat intelligence (CTI) analyst** takes to convert ingested CTI into **actionable hunt packages**.

## Why this exists

There is no established open documentation for **building a hunt package**, and no shared library of **prompts** to automate that work. This repo aims to fill both gaps.

## Core idea

CTI that stays as narrative reports or raw IOC lists often fails at the handoff to operational teams. A **hunt package** is the intelligence product that makes the handoff operational: ATT&CK-mapped behaviors, context for interpretation, and starting points for queries—not finished detection rules.

Packages are written for **threat hunters**, **detection engineers**, or **both**, after a relevance check against the organization’s technology inventory ([docs/org-profile.md](docs/org-profile.md)).

See the full problem statement: [docs/problem.md](docs/problem.md).

## Inspiration and sources

Listed in **inspiration order** (what started this project first).

| Source | Contribution |
|--------|----------------|
| Nick Tsamis (Relevant Tech Group), *Same Game, Different Positions…*, **Cyber Hawaii Annual Cybersecurity Conference, 24 June 2026** — **not publicly released** (local PDF gitignored) | **Primary inspiration.** Structured intel handoffs, role seams (intel → hunt → SOC → NOC), common languages, AI-after-process |
| [Analyst1 — Threat Hunting with Intelligence](https://analyst1.com/cyberpedia/threat-hunting-with-intelligence/) | Defines the **hunting package** and the CTI↔hunt workflow |
| [HEARTH](https://dispatch.thorcollective.com/p/introducing-hearth) (THOR Collective) | Community hunt-hypothesis library patterns; PEAK-aligned structure |

Full citations: [docs/sources.md](docs/sources.md).

## Documentation map

| Document | Status |
|----------|--------|
| [docs/pitch.md](docs/pitch.md) | Pitch / justification for the workflow |
| [docs/pitch-slides.md](docs/pitch-slides.md) | PowerPoint copy deck (slides + presenter notes) |
| [docs/problem.md](docs/problem.md) | Problem definition |
| [docs/sources.md](docs/sources.md) | Source attribution |
| [docs/schema.md](docs/schema.md) | Hunt package schema and quality criteria |
| [docs/workflow.md](docs/workflow.md) | CTI → hunt package workflow |
| [docs/prompts-and-agents.md](docs/prompts-and-agents.md) | Prompt and agent specifications (design authority) |
| [docs/org-profile.md](docs/org-profile.md) | Organization technology inventory (local relevance) |
| [agents/](agents/README.md) | Runnable agent prompts (01–08), including Sigma generation |
| [examples/](examples/README.md) | Worked pipeline runs and final packages |

## Repository status

Core documentation and **runnable agents** are in place.

**Next:**

1. Run the pipeline on a CTI report; save outputs under [examples/](examples/README.md)  
2. Evaluation criteria for agent output quality  

## License / use

Conceptual and documentation-first. Treat unpublished conference material in this repo according to the attribution rules in [docs/sources.md](docs/sources.md); do not present the Tsamis briefing as a public web source.
