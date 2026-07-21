# Hunt Package Schema

## Purpose

This document defines the **hunt package**: the CTI-authored operational product that turns ingested threat intelligence into an actionable starting point for **threat hunters**, **detection engineers**, or **both**.

It synthesizes:

- Analyst1’s definition of a hunting package<sup>[[2]](sources.md#2-analyst1--threat-hunting-with-intelligence)</sup>
- Tsamis’s structured intel-product and handoff practice<sup>[[1]](sources.md#1-nick-tsamis--cyber-workforce-briefing-not-publicly-released)</sup>
- HEARTH/PEAK-compatible hunt-hypothesis structure<sup>[[3]](sources.md#3-hearth-thor-collective--hunt-library-and-peak-alignment)</sup>

A hunt package is **not** a finished production detection rule, raw IOC list, or narrative report. It is an intelligence-informed, structured handoff that a hunter or detection engineer can open and act on without re-deriving adversary context or behavioral observables.

### Deliverable set (package + Sigma sidecar)

Each complete release is a **set**, not a single mega-document:

| Artifact | Contents | Purpose |
|----------|----------|---------|
| **Hunt package** (`HP-YYYY-NNN.md`) | Hypothesis, ATT&CK, observables, data sources, **short** query starters, **index** of Sigma rules | Human-scannable handoff |
| **Sigma bundle** (`sigma/`) | Portable detection-as-code (YAML files) | Shared intermediate for Hunt *and* DE to process, convert, test, and tune |

**Do not** embed full Sigma YAML bodies in the package Markdown (length and reviewability). The package **indexes** rules; files live under `sigma/`.

### Project extensions (explicit)

Analyst1 scopes the hunting package to the CTI↔**hunt** connection. This project keeps that definition and adds:

| Extension | Rationale |
|-----------|-----------|
| **Primary audience: Hunt, DE, or Both** | Same structured extraction serves detection engineering when the intel is better suited to detection work (or to both teams). |
| **`affected_products`** | Refines Tsamis asset class for CVE/product-scoped intel so recipients can filter relevance quickly. |
| **Dual-style hypothesis language** | Strong “should/will” for hunt-primary; lighter “could” allowed for DE-primary. |
| **Sigma sidecar + `sigma_artifacts` index** | Hunt and DE both need processable detection-as-code; keep the package lean (Tsamis-style Sigma execution form without bloating the narrative product). |

## Core Schema

Fields are marked **Required**, **Recommended**, or **Optional**. All packages should be versioned and citable back to source intelligence.

**ID convention (default):** `HP-YYYY-NNN` (e.g., `HP-2026-001`). Organizations may substitute their own scheme if IDs remain unique and stable.

| Field | Required | Description | Source basis |
|-------|----------|-------------|--------------|
| **id** | Yes | Unique package identifier (default `HP-YYYY-NNN` or org-specific) | Project convention |
| **title** | Yes | Concise descriptive name | HEARTH, common practice |
| **primary_audience** | Yes | `hunt` \| `de` \| `both` — who should act on this package first | Project extension |
| **actor_or_campaign** | Yes | Named threat actor, intrusion set, or campaign (or “Unknown / TTP-only”) | Tsamis, Analyst1 |
| **hypothesis** | Yes | One testable statement of expected observable behavior. Hunt-primary / both: prefer strong “should/will” language. DE-primary: a lighter “could” formulation is acceptable. | Tsamis, HEARTH |
| **attck_techniques** | Yes | List of MITRE ATT&CK technique IDs (e.g., `T1571`, `T1078.003`) with optional tactic names | All three sources |
| **behavioral_observables** | Yes | Concrete description of **how** the actor or campaign was observed using each TTP, including relevant context from the source report. | Analyst1, Tsamis |
| **data_sources** | Yes | Telemetry or log sources the recipient should query. Category-level names and local-inventory placeholders are acceptable. | Tsamis, HEARTH |
| **suggested_query_logic** | Yes | **Short** starting-point query patterns or pseudocode (not full Sigma files, not production SIEM rules). Prefer portable expressions. **At least one short starter per ATT&CK technique**. Keep each starter scannable (a few lines of intent/logic, not multi-page YAML). | Analyst1, Tsamis |
| **sigma_artifacts** | Yes | Index of companion Sigma rules (not full YAML). Each entry: `technique_id`, `path` (relative to package), `title`, `level` (optional), `status` (e.g. `candidate`). Bundle lives under `sigma/` (see below). Prefer **≥1 Sigma rule file per ATT&CK technique** unless an entry documents `status: n/a` with a short reason. | Project extension (Tsamis Sigma execution pattern) |
| **source_citations** | Yes | Links or references to the originating intelligence | Project principle |
| **created / updated** | Yes | ISO timestamps and author/team | Common practice |
| **adversary_context** | Recommended | Typical behavior, motivations, historical patterns | Analyst1 |
| **asset_classes** | Recommended | Target asset types or environment segments | Tsamis |
| **affected_products** | Recommended | Specific products/technologies; **effectively required** when intel is product- or CVE-scoped | Project extension |
| **confidence** | Recommended | High / Medium / Low plus limitations | Tsamis handoff practice |
| **related_packages_or_hunts** | Optional | Links to related packages or HEARTH-style hunt IDs | HEARTH compatibility |
| **false_positive_notes** | Optional | Known benign activity that may match the observables | HEARTH |
| **recommended_coas** | Optional | **High-level** COA / D3FEND *hints* only—not full runbooks | Tsamis (bounded) |

### Sigma sidecar layout

```text
HP-YYYY-NNN.md              # lean hunt package (indexes sigma/)
sigma/
  README.md                 # index: technique → file, status, notes
  T1059.001_short_slug.yml  # one rule file per technique (or per distinct detection idea)
  ...
```

**Length / review rules:**

- Package Markdown: **index only** for Sigma (paths, titles, technique IDs, status)—never full rule bodies.  
- Prefer **one YAML file per technique** (or per distinct detection idea if one technique needs multiple rules).  
- Status language: `candidate` / `draft` / `needs-localization`—never claim production SIEM deployment.  
- Hunt and DE both **process** the bundle next (convert, test, tune); CTI does not ship finished org detections.

### Example package section (index only)

```markdown
## Detection artifacts (Sigma)

| technique_id | title | path | status |
|--------------|-------|------|--------|
| T1547.001 | Deno Run Key Persistence | sigma/T1547.001_deno_run_key.yml | candidate |

See `sigma/README.md` for the full index. Rule bodies are not inlined.
```

### Minimal viable package

A release is complete when:

1. Every **Required** package field is present (including short starters per technique and `sigma_artifacts` index).  
2. The `sigma/` bundle exists with the referenced files (unless every missing rule has a documented `n/a` reason).  
3. The package is self-contained for *understanding* the threat—recipients still open `sigma/` to process rules.  
4. When intel is CVE- or product-specific, `affected_products` is populated.

## Quality Criteria

A high-quality release:

1. **Survives the handoff** — Hunt/DE can act without re-analyzing the source PDF.  
2. **Is behavior-focused** — Observables over pure IOCs.  
3. **Uses shared language** — Canonical ATT&CK; clear data-source categories.  
4. **Is testable** — Hypothesis can be confirmed/refuted with listed data sources and Sigma candidates.  
5. **Carries lineage** — Claims trace to cited intelligence.  
6. **Leaves room for local expertise** — Starters and Sigma are candidates, not production rules.  
7. **Is concise** — Package stays scannable; bulk detection-as-code lives in `sigma/`.  
8. **Scopes relevance** — `primary_audience` and `affected_products` when applicable.  
9. **Covers techniques** — ≥1 short query starter **and** ≥1 Sigma file (or documented N/A) per technique.  
10. **Does not pretend production** — No “deployed rule” language for pipeline outputs.

## Out of scope for the package / pipeline outputs

- Production SIEM content that has been tuned, approved, and deployed in a specific org  
- Full organization-specific data-source inventories inside the package  
- Fully autonomous execution or response actions  
- Full SOC/NOC coordination or production D3FEND procedures  
- Replacement of community hunt libraries (packages may seed HEARTH-compatible work)  
- Inlining multi-page Sigma YAML into the hunt package Markdown  

## Relationship to other artifacts

| Artifact | Owner | Relationship to hunt package |
|----------|-------|------------------------------|
| Raw intel report / advisory | External or CTI | Input; package is the structured extraction |
| [Organization profile](org-profile.md) | Local CTI / security engineering | Relevance judgment only |
| IOC feed item | CTI / TIP | May inform the package; insufficient alone |
| **Sigma sidecar (`sigma/`)** | CTI authors; Hunt & DE process | **Companion deliverable** of this pipeline—candidates, not production |
| HEARTH-style hunt hypothesis | Hunter / community | Compatible output shape; package can seed one |
| Production SIEM/EDR rule | Detection engineering | Downstream after DE processes Sigma candidates |
| Incident / ticket | SOC | Later handoff that can reference package + Sigma paths |

## Next steps

- CTI → hunt package workflow → **[workflow.md](workflow.md)**
- Prompts and agent specifications → **[prompts-and-agents.md](prompts-and-agents.md)**
