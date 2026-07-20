# Hunt Package Schema

## Purpose

This document defines the **hunt package**: the CTI-authored operational product that turns ingested threat intelligence into an actionable starting point for **threat hunters**, **detection engineers**, or **both**.

It synthesizes:

- Analyst1’s definition of a hunting package<sup>[[2]](sources.md#2-analyst1--threat-hunting-with-intelligence)</sup>
- Tsamis’s structured intel-product and handoff practice<sup>[[1]](sources.md#1-nick-tsamis--cyber-workforce-briefing-not-publicly-released)</sup>
- HEARTH/PEAK-compatible hunt-hypothesis structure<sup>[[3]](sources.md#3-hearth-thor-collective--hunt-library-and-peak-alignment)</sup>

A hunt package is **not** a finished detection rule, raw IOC list, or narrative report. It is an intelligence-informed, structured handoff that a hunter or detection engineer can open and act on without re-deriving adversary context or behavioral observables.

### Project extensions (explicit)

Analyst1 scopes the hunting package to the CTI↔**hunt** connection. This project keeps that definition and adds:

| Extension | Rationale |
|-----------|-----------|
| **Primary audience: Hunt, DE, or Both** | Same structured extraction serves detection engineering when the intel is better suited to detection work (or to both teams). |
| **`affected_products`** | Refines Tsamis asset class for CVE/product-scoped intel so recipients can filter relevance quickly. |
| **Dual-style hypothesis language** | Strong “should/will” for hunt-primary; lighter “could” allowed for DE-primary. |

## Core Schema

Fields are marked **Required**, **Recommended**, or **Optional**. All packages should be versioned and citable back to source intelligence.

**ID convention (default):** `HP-YYYY-NNN` (e.g., `HP-2026-001`). Organizations may substitute their own scheme if IDs remain unique and stable.

| Field | Required | Description | Source basis |
|-------|----------|-------------|--------------|
| **id** | Yes | Unique package identifier (default `HP-YYYY-NNN` or org-specific) | Project convention |
| **title** | Yes | Concise descriptive name | HEARTH, common practice |
| **primary_audience** | Yes | `hunt` \| `de` \| `both` — who should act on this package first | Project extension |
| **actor_or_campaign** | Yes | Named threat actor, intrusion set, or campaign (or “Unknown / TTP-only”) | Tsamis, Analyst1 |
| **hypothesis** | Yes | One testable statement of expected observable behavior. Hunt-primary / both: prefer strong “should/will” language (e.g., “If Salt Typhoon is present, we should observe SSH on non-standard ports…”). DE-primary: a lighter “could” formulation is acceptable (e.g., “Adversaries could exploit this input-validation flaw to achieve…”) | Tsamis, HEARTH |
| **attck_techniques** | Yes | List of MITRE ATT&CK technique IDs (e.g., `T1571`, `T1078.003`) with optional tactic names | All three sources |
| **behavioral_observables** | Yes | Concrete description of **how** the actor or campaign was observed using each TTP, including relevant context from the source report (not just technique names or generic patterns). Capture the specific implementation details that make the behavior recognizable in telemetry. | Analyst1, Tsamis |
| **data_sources** | Yes | Telemetry or log sources the recipient should query (e.g., network flow, auth logs, device syslog). Category-level names and local-inventory placeholders are acceptable; do not embed a full org inventory in the package. | Tsamis, HEARTH |
| **suggested_query_logic** | Yes | Starting-point query patterns or Sigma-style logic (not production-ready rules). Prefer portable expressions. **At least one suggested query logic starter per ATT&CK technique** listed in the package is required; more are welcome when useful. | Analyst1, Tsamis (Sigma example) |
| **source_citations** | Yes | Links or references to the originating intelligence (advisory, report, collection) | Project principle |
| **created / updated** | Yes | ISO timestamps and author/team | Common practice |
| **adversary_context** | Recommended | Typical behavior, motivations, historical patterns, or notes that help the recipient interpret findings | Analyst1 |
| **asset_classes** | Recommended | Target asset types or environment segments (e.g., network edge devices, VPN appliances). Prefer terms aligned with [org-profile.md](org-profile.md) when they fit. | Tsamis |
| **affected_products** | Recommended | Specific products, technologies, or appliances (vendor + product + version range or CPE where known). Especially valuable for CVE/POC-driven packages. **Treat as effectively required** when the source intelligence is product- or CVE-scoped. | Project extension |
| **confidence** | Recommended | Author confidence in relevance and completeness (High / Medium / Low) plus any limitations or gaps | Tsamis handoff practice |
| **related_packages_or_hunts** | Optional | Links to related packages or HEARTH-style hunt IDs | HEARTH compatibility |
| **false_positive_notes** | Optional | Known benign activity that may match the observables | HEARTH |
| **recommended_coas** | Optional | **High-level** courses of action or D3FEND-aligned *hints* only (e.g., “consider network traffic filtering for non-standard SSH”). Not full response playbooks, ownership matrices, or SOC/NOC runbooks—those remain downstream. | Tsamis (bounded) |

### Minimal viable package

A package is considered complete when it contains every **Required** field (including ≥1 query starter per technique) and is self-contained enough that a hunter or detection engineer does not need to re-read the original narrative report to begin work. When the source intelligence is CVE- or product-specific, `affected_products` should also be populated.

## Quality Criteria

A high-quality hunt package:

1. **Survives the handoff** — A hunter or detection engineer can formulate environment-specific queries or detection logic without additional meetings or re-analysis of the source PDF.
2. **Is behavior-focused** — Emphasizes observable TTP patterns (with source context) over pure IOCs.
3. **Uses shared language** — ATT&CK IDs are canonical; data-source names are unambiguous within the organization.
4. **Is testable** — The hypothesis can be confirmed or refuted (or detection opportunities evaluated) with the listed data sources.
5. **Carries lineage** — Every claim is traceable to cited intelligence.
6. **Leaves room for local expertise** — Suggested queries are starting points, not finished detections; asset, product, and data-source fields accept local inventory placeholders.
7. **Is concise** — Prefer structured fields over long narrative.
8. **Scopes relevance** — Declares `primary_audience` and uses `affected_products` (when applicable) so recipients can immediately determine whether and how the package applies.
9. **Covers techniques** — Provides at least one suggested query logic starter per listed ATT&CK technique (**required**).

## Out of scope for the package itself

- Production detection rules or SIEM content (downstream products of a successful hunt or DE effort)
- Full organization-specific data-source inventories (packages reference **categories**; local mapping is the recipient’s contribution; org-wide inventory lives in [org-profile.md](org-profile.md) for relevance, not inside every package)
- Fully autonomous execution or response actions
- Full SOC/NOC coordination or production D3FEND procedures (optional high-level COA hints only)
- Replacement of community hunt libraries (packages may be exported into HEARTH-compatible form)

## Relationship to other artifacts

| Artifact | Owner | Relationship to hunt package |
|----------|-------|------------------------------|
| Raw intel report / advisory | External or CTI | Input; package is the structured extraction |
| [Organization profile](org-profile.md) | Local CTI / security engineering | Used for relevance judgment; not copied wholesale into the package |
| IOC feed item | CTI / TIP | May inform the package but is insufficient alone |
| HEARTH-style hunt hypothesis | Hunter / community | Compatible output shape; package can seed one |
| Sigma / detection rule | Detection engineering | Downstream product; package can seed DE work directly |
| Incident / ticket | SOC | Later handoff that can reference the package |

## Next steps

- CTI → hunt package workflow → **[workflow.md](workflow.md)**
- Prompts and agent specifications → **[prompts-and-agents.md](prompts-and-agents.md)**
- Example package with sample agent I/O (planned)
