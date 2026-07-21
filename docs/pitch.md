# thrintellyst-workflow: Structured Handoffs for Intel-Driven Defense

## Executive summary

Cyber threat intelligence often dies in the handoff. Reports and blogs land in tickets or chat; hunters and detection engineers re-derive adversary behavior from narrative prose; leadership wonders why intel spend does not clearly reduce risk or dwell time.

**One-line promise:** a documented, agent-assisted workflow that turns ingested CTI into a schema-complete hunt package hunters and detection engineers can open and use immediately.

**thrintellyst-workflow** is that promise in practice: an open definition of the **hunt package**, a companion **Sigma sidecar** (candidates for Hunt and DE to process), a step-by-step **CTI → package** process, and **runnable agents** that assist extraction, drafting, and quality checks—while humans keep ownership of relevance, quality, and handoff.

A worked example ([examples/HP-2026-001](../examples/HP-2026-001/)) already shows the full pipeline on public CTI (TAG-150 / DinDoor / DenoRAT / NightshadeC2), from relevance decision through a QA-passed package.

---

## The problem

### What breaks today

| Common pattern | Why it fails |
|----------------|--------------|
| Forward a PDF or blog link | Narrative does not survive the handoff; recipients re-analyze from scratch |
| Paste IOC lists | Indicators without behavior, data sources, or a testable hypothesis |
| “Someone should hunt this” | No owner, no quality bar, no shared language (ATT&CK, telemetry) |
| Separate CTI / Hunt / DE rework | Same report analyzed three times in three tools |

These are often **coordination and process failures**, not missing tools. More feeds, platforms, or unguided AI output do not fix a handoff that was never defined.

### Who feels it

| Role | Pain |
|------|------|
| **CTI analyst** | Effort does not convert into operational action; unclear package standard |
| **Threat hunter** | Cold start; weak hypotheses; wrong logs; time lost re-reading sources |
| **Detection engineer** | Weak lineage from intel → detection starters |
| **SOC / leadership** | Intel investment hard to connect to faster detection or lower dwell |

### Why tooling and freeform AI are not enough

- A TIP or ticket is a **channel**, not a **product definition**. Without a schema, every handoff is ad hoc.  
- Models can summarize reports fluently and still produce unstructured prose that hunters cannot execute.  
- **Process and common languages first**—then AI accelerates translation into those structures. Humans still own operational outcomes.

---

## The solution

### What we built

**thrintellyst-workflow** documents and operationalizes the CTI-side pipeline:

```text
Ingest → Relevance (org profile) → Extract & structure → Draft package → QA → Handoff
              ↑ hard human gates at relevance, draft review, and final QA
```

| Artifact | Role |
|----------|------|
| [schema.md](schema.md) | What a hunt package must contain |
| [workflow.md](workflow.md) | How CTI produces it |
| [org-profile.md](org-profile.md) | Local products/assets for relevance (kept separate from packages) |
| [agents/](../agents/README.md) | Runnable prompts for each step (01–08), including Sigma generation |
| [examples/](../examples/README.md) | Worked runs, final packages, and `sigma/` sidecars |

### What a hunt package is

Aligned with Analyst1’s **hunting package** concept and extended for this project:

- **Is:** an intelligence-informed, structured handoff—hypothesis, ATT&CK techniques, behavioral observables (how TTPs were used), data sources, **short** query starters, context, citations—plus an index to a companion **`sigma/`** rule bundle.  
- **Is not:** a finished **production** detection rule, a raw IOC feed item, a full IR runbook, or a mega-document of inlined YAML.  
- **Audience:** threat hunting, detection engineering, or **both** (project extension of the classic CTI↔hunt product).

Recipients should begin environment-specific work **without re-reading the original narrative report**. Hunt and DE then **process** Sigma candidates (convert, test, tune) under their own workflows.

### How agents assist (without taking the wheel)

| Agent | Job | Human gate |
|-------|-----|------------|
| 01 Relevance Classifier | Produce package? Hunt / DE / both / none | **Hard** |
| 02 TTP Extractor | Canonical ATT&CK + source excerpts | Soft |
| 03 Observables & Context | Behaviors, data sources, products, context | Soft |
| 04 Hypothesis Drafter | Testable hypothesis (style by audience) | Soft |
| 05 Query Starter Generator | ≥1 **short** starter per technique (in package) | Soft |
| 06 Sigma Generator | Candidate rules → `sigma/` sidecar | Soft |
| 07 Package Assembler | Lean schema draft + Sigma **index only** | **Hard** |
| 08 QA Checker | Pass/fail for package **and** `sigma/` | **Hard** |

No agent deploys production detections or executes hunts. Hard gates cannot be skipped.

---

## Why this approach works

### 1. Grounded in practice

| Source | Contribution to this repo |
|--------|---------------------------|
| **Nick Tsamis** (Cyber Hawaii, 24 June 2026; not publicly released) | **Primary inspiration**—structured intel products, role seams (intel → hunt → SOC → NOC), AI after process |
| **Analyst1** | Definition of the hunting package and CTI↔hunt handoff content |
| **HEARTH / PEAK** (THOR Collective) | Structured, shareable hunt-hypothesis patterns |

Full citations: [sources.md](sources.md).

### 2. Process before automation

Schema and workflow are the authority. Agents implement steps; they do not invent a parallel process. That is the difference between “AI wrote a summary” and “AI filled a handoff product under human control.”

### 3. One extraction, two consumers

CTI performs structured extraction once. `primary_audience` routes the same package to Hunt, DE, or both—avoiding duplicate re-analysis of the same advisory.

### 4. A real quality bar

Required fields include hypothesis, ATT&CK, behavioral observables with source context, data sources, **at least one short query starter per technique**, a **`sigma_artifacts` index** (full rules in `sigma/`), source citations, and primary audience. QA checks the package and sidecar, and rejects production-deployment claims for pipeline outputs.

### 5. Portable and low lock-in

- Model-agnostic prompts; manual chat works today  
- No requirement to replace SIEM, EDR, TIP, or community hunt libraries  
- Org inventory lives in org-profile for relevance—not bloated into every package  

---

## Proof: example HP-2026-001

**Source:** eSentire TRU public analysis of TAG-150 tradecraft (DinDoor, DenoRAT, NightshadeC2 / ClickFix chain), TLP:CLEAR.  
**Location:** [examples/HP-2026-001/](../examples/HP-2026-001/)

| Step | Artifact | Takeaway |
|------|----------|----------|
| Source control | `00-source.md` | Citation, TLP, controlled excerpts |
| Relevance | `01-relevance.json` | `produce_package: true`, **audience: both** |
| TTPs | `02-ttps.json` | Canonical ATT&CK extraction with source excerpts |
| Observables | `03-observables.json` | Procedure-level behaviors + package data sources |
| Hypothesis | `04-hypothesis.json` | Testable “if present, we should observe…” chain |
| Query starters | `05-query-starters.json` | Per-technique starters, not production rules |
| Package | `HP-2026-001.md` | Full schema-shaped handoff |
| QA | `07-qa.json` | **`pass: true`**, gaps empty |

### Before vs after

| Without this workflow | With thrintellyst-workflow |
|-----------------------|----------------------------|
| Forward blog URL | Package ID + structured fields |
| “Hunt for TAG-150 / Deno” | Observable chain: ClickFix → MSI/PowerShell → Deno → Run key → JWT C2 → reflective load |
| IOC dump | Data sources + per-technique query starters |
| Unclear owner | `primary_audience: both` |
| Unknown quality | Human gates + QA pass with explicit warnings |

### Credibility over hype

QA recorded honest warnings (e.g., no filled org-profile; capability vs observed behavior; starters need local SIEM/EDR syntax). That is a feature: the process surfaces limits instead of hiding them in narrative confidence.

---

## Organizational value

### Outcomes

- Faster path from “intel published” to “first hunt or DE action”  
- Consistent handoff quality across analysts and shifts  
- Clear lineage: source → package → hunt finding or detection candidate  
- Less duplicated re-analysis; shared ATT&CK language across CTI, Hunt, and DE  

### Metrics worth tracking in a pilot

| Metric | Why it matters |
|--------|----------------|
| % of priority CTI items that produce a package within N hours | Throughput of the handoff |
| % packages that pass QA on first review | Process and agent quality |
| Hunt/DE feedback: “started without re-reading the full source” | Handoff survival |
| Packages that seed hunts, findings, or detection candidates | Operational ROI |

### Operating model

- **CTI** owns package quality and relevance decisions  
- **Hunt / DE** consume packages and return feedback  
- **Org-profile** maintained jointly (products, asset classes, scope notes)  
- **Hard gates** are non-negotiable—AI does not auto-handoff  

---

## Non-goals (what this is not)

- Not a commercial TIP, SIEM, or SOAR product  
- Not fully autonomous hunting or auto-deployed detections  
- Not a replacement for HEARTH or other community hunt libraries (packages can *seed* compatible work)  
- Not finished production detection content  
- Not a substitute for org-specific telemetry expertise—packages leave room for local calibration  

---

## Adoption path

### Phase 0 — Pilot (1–2 weeks)

1. Fill [org-profile.md](org-profile.md) for your environment.  
2. Run 3–5 CTI items (start with public or TLP:CLEAR sources) through [agents/](../agents/README.md).  
3. Save outputs under `examples/<case-id>/` using the layout in [examples/README.md](../examples/README.md).  
4. Compare freeform handoffs vs schema packages with Hunt or DE partners.  

### Phase 1 — Embed

- Ticket / TIP / wiki template mirrors the schema  
- “Hunt/DE ready” requires QA pass + human approval  
- Feedback from Hunt/DE updates CTI practice and org-profile  

### Phase 2 — Scale

- Optional light orchestration (scripted agent calls with pauses at hard gates)  
- Evaluation criteria for agent output quality  
- Package library and pilot metrics  

### The ask

- Named owners: CTI lead + Hunt and/or DE partner  
- Commitment to pilot 3–5 packages  
- Agreement that **forwarding a PDF is not the handoff standard**  

---

## Closing

Seams between intel, hunt, detection, and operations are where threats thrive. **thrintellyst-workflow** closes the CTI→Hunt/DE seam with a defined product, a repeatable process, and agent assistance under human control.

**One-line promise, again:** a documented, agent-assisted workflow that turns ingested CTI into a schema-complete hunt package (with processable Sigma candidates) hunters and detection engineers can open and use immediately.

---

## Further reading

| Document | Purpose |
|----------|---------|
| [problem.md](problem.md) | Formal problem definition and scope |
| [schema.md](schema.md) | Hunt package fields and quality criteria |
| [workflow.md](workflow.md) | Step-by-step CTI process |
| [prompts-and-agents.md](prompts-and-agents.md) | Agent design authority |
| [sources.md](sources.md) | Citations (Tsamis, Analyst1, HEARTH) |
| [../agents/README.md](../agents/README.md) | How to run the agents |
| [../examples/HP-2026-001/](../examples/HP-2026-001/) | Worked pipeline example |
