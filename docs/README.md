# Documentation

Conceptual documentation for **thrintellyst-workflow**: prompts and process for turning CTI into actionable hunt packages for **threat hunters**, **detection engineers**, or both.

## Contents

| Document | Description |
|----------|-------------|
| [pitch.md](pitch.md) | Justification and pitch: structured handoffs for intel-driven defense |
| [pitch-slides.md](pitch-slides.md) | Slide-by-slide PowerPoint copy deck (on-slide text + presenter notes) |
| [problem.md](problem.md) | Problem definition, scope, and desired end state |
| [sources.md](sources.md) | Source citations and how to attribute them |
| [schema.md](schema.md) | Hunt package schema and quality criteria |
| [workflow.md](workflow.md) | CTI → hunt package workflow (step-by-step) |
| [prompts-and-agents.md](prompts-and-agents.md) | Prompt and agent specifications (design authority) |
| [org-profile.md](org-profile.md) | Organization technology inventory (used by Relevance Classifier) |

Related (outside `docs/`):

| Path | Description |
|------|-------------|
| [../agents/](../agents/README.md) | Runnable agent prompt files (01–08), including Sigma generation |
| [../examples/](../examples/README.md) | Worked runs and final packages |

## Documentation principles

1. **List Nick Tsamis’s briefing first** among inspirations: it is the origin of this project (Cyber Hawaii, **24 June 2026**; not publicly released; local PDF gitignored).  
2. **Cite primary sources** for definitional claims (especially structured handoffs, “hunt package,” and HEARTH/PEAK alignment). Label **project extensions** (e.g., dual Hunt/DE audience) explicitly.  
3. Keep **process and schema** authoritative; `agents/` implements them, not the reverse.  
4. Keep **org-profile** local and separate from package contents.  

## Planned next

- Example package(s) under `examples/` from a live CTI run  
- Evaluation criteria for agent output quality  
