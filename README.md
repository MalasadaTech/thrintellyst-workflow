# thrintellyst-workflow

A conceptual repository for documenting—and eventually automating with prompts and agents—the steps a **cyber threat intelligence (CTI) analyst** takes to convert ingested CTI into **actionable hunt packages**.

## Why this exists

There is no established open documentation for **building a hunt package**, and no shared library of **prompts** to automate that work. This repo aims to fill both gaps.

## Core idea

CTI that stays as narrative reports or raw IOC lists often fails at the handoff to threat hunters. A **hunt package** is the intelligence product that makes the handoff operational: ATT&CK-mapped behaviors, hunter-oriented context, and starting points for queries—not finished detection rules.

See the full problem statement: [docs/problem.md](docs/problem.md).

## Inspiration and sources

Listed in **inspiration order** (what started this project first).

| Source | Contribution |
|--------|----------------|
| Nick Tsamis (Relevant Tech Group), *Same Game, Different Positions…*, **Cyber Hawaii Annual Cybersecurity Conference, 24 June 2026** — **not publicly released** (local PDF gitignored) | **Primary inspiration.** Structured intel handoffs, role seams (intel → hunt → SOC → NOC), common languages, AI-after-process |
| [Analyst1 — Threat Hunting with Intelligence](https://analyst1.com/cyberpedia/threat-hunting-with-intelligence/) | Defines the **hunting package** and the CTI↔hunt workflow |
| [HEARTH](https://dispatch.thorcollective.com/p/introducing-hearth) (THOR Collective) | Community hunt-hypothesis library patterns; PEAK-aligned structure |

Full citations: [docs/sources.md](docs/sources.md).

## Repository status

Early documentation phase. Current focus:

1. Problem definition  
2. Source attribution  
3. (Next) Hunt package schema and workflow  
4. (Later) Prompt / agent designs  

## License / use

Conceptual and documentation-first. Treat unpublished conference material in this repo according to the attribution rules in [docs/sources.md](docs/sources.md); do not present the Tsamis briefing as a public web source.
