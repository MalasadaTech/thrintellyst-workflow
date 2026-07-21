# CTI → Hunt Package Workflow

## Purpose

Step-by-step process a CTI analyst (or supervised agent) follows to turn ingested threat intelligence into a complete **release**: a schema-compliant hunt package **plus** a companion **Sigma sidecar** that Hunt and DE can process.

**Produce a package when the intelligence has actionable TTPs *and* passes relevance** (Hunt-primary, DE-primary, or Both). Do not produce a full package for pure IOCs, no-TTP items, or content with no meaningful overlap to the [organization profile](org-profile.md)—route those elsewhere (e.g., IOC blocklists, vulnerability management).

The primary audience may be Threat Hunting, Detection Engineering (DE), or both. Downstream execution of hunts, conversion of Sigma to stack-specific content, and production deployment remain with Hunt/DE (see Tsamis for the fuller operational chain).

Grounded in:
- Tsamis structured intel-to-hunt handoff<sup>[[1]](sources.md#1-nick-tsamis--cyber-workforce-briefing-not-publicly-released)</sup>
- Analyst1 hunting-package definition<sup>[[2]](sources.md#2-analyst1--threat-hunting-with-intelligence)</sup>
- HEARTH/PEAK hypothesis patterns<sup>[[3]](sources.md#3-hearth-thor-collective--hunt-library-and-peak-alignment)</sup>

## High-level flow

```
Ingest → Relevance → Extract & Structure → Draft (starters + Sigma) → Assemble → QA → Handoff
```

## Steps

### 1. Ingest
**Input**: Vendor report, government advisory (e.g., CISA), open-source research, internal collection, or TIP item.  
**Action**: Capture the source, timestamp, and any existing tags/IOCs.  
**Output**: Source record ready for analysis.  
**Note**: Prefer primary sources; record TLP and citation details immediately.

### 2. Relevance judgment
**Action**: Decide whether the intelligence warrants a structured package and who the primary audience should be.  
Consult the current [Organization Profile / Technology Inventory](org-profile.md) when making the decision.
- Does it describe observable adversary behavior (TTPs) rather than pure IOCs?
- Is it relevant to the organization’s listed products, technologies, or asset classes?
- For CVE/product-specific items: is there overlap with the org-profile products list?

**Outcomes**:
- **Hunt-primary** — strong behavioral hypothesis suitable for proactive hunting.
- **DE-primary** — better suited to detection engineering (e.g., clear vulnerability exploitation path, limited hunt surface). Hypothesis may use lighter “could” language.
- **Both** — package is useful to both teams.
- **Neither** — pure IOCs, no actionable TTPs, or no relevance to the org-profile → archive or route to vulnerability management / other processes **without** a full package.

In all cases where a package is produced, the CTI analyst still performs the structured extraction so the receiving team does not repeat that work.

### 3. Extract & structure
**Action**: Pull the elements required by the schema:
- Actor / campaign (or mark TTP-only)
- ATT&CK techniques (canonical IDs)
- Behavioral observables — **how** the actor was observed using each TTP, including context from the source report
- **Data sources** the behaviors would appear in (package-level list; category names OK)
- Affected products / technologies (especially for CVEs)
- Adversary context and any confidence caveats
**Output**: Structured notes or intermediate object. Narrative text is reduced to fields.

### 4. Draft package content and Sigma candidates
**Action**: Populate every Required schema field and as many Recommended fields as the source supports; generate companion Sigma files.

Key artifacts:

| Artifact | Requirement |
|----------|-------------|
| **primary_audience** | `hunt` \| `de` \| `both` |
| **Hypothesis** | Hunt/both: strong “should/will”; DE-primary: “could” OK |
| **Behavioral observables** | Observed usage + source context per TTP |
| **data_sources** | Category-level rollup |
| **Suggested query logic** | **Short** starters only (≥1 per technique)—not full YAML |
| **Sigma sidecar** | Under `sigma/`; prefer ≥1 rule file per technique; package gets **index only** (`sigma_artifacts`) |
| **affected_products** | When intel is product- or CVE-scoped |
| **recommended_coas** | Optional high-level hints only |

**Sigma notes:**
- Rules are **candidates** for Hunt and DE to process (review, convert, test, tune)—not production deployments.  
- Prefer one file per technique (or per distinct detection idea).  
- Do not inline multi-page YAML into the hunt package Markdown.

**Output**: Structured field content + `sigma/*.yml` (+ `sigma/README.md` index) ready to assemble.

### 5. Assemble the release
**Action**: Format the lean hunt package (`HP-YYYY-NNN.md`) with all Required fields and the **Detection artifacts (Sigma)** index pointing at `sigma/`.  
**Output**: Draft package + sidecar folder conforming to [schema.md](schema.md).

### 6. Quality assurance
**Checklist** (must pass before handoff):
- [ ] All Required package fields present and non-empty
- [ ] `primary_audience` set
- [ ] Hypothesis present and appropriate to the primary audience
- [ ] ATT&CK IDs are canonical
- [ ] Behavioral observables describe *how* the TTP was observed, with source context
- [ ] `data_sources` present (category-level OK)
- [ ] At least one **short** suggested query starter **per** technique
- [ ] `sigma_artifacts` index present; referenced files exist under `sigma/` (or documented N/A)
- [ ] Prefer ≥1 Sigma file per technique; no full Sigma bodies inlined in package MD
- [ ] Sigma rules labeled as candidates / needs-localization—not “production”
- [ ] `affected_products` populated if source is CVE/product-specific
- [ ] Source citations complete and traceable
- [ ] Package is self-contained for understanding (recipient still opens `sigma/` for rules)
- [ ] No finished production SIEM rules masquerading as starters or Sigma candidates
- [ ] If `recommended_coas` present: high-level hints only

**Action**: Revise or reject. Human review remains mandatory even when agents assist.

### 7. Handoff
**Action**: Deliver the **release** (package + `sigma/` sidecar) to the appropriate team(s).
- Threat Hunting (hunt-primary or both) — process Sigma against historical data; refine; confirm/refute hypothesis  
- Detection Engineering (DE-primary or both) — process Sigma into stack-specific candidates; tune; promote only after normal DE lifecycle  

**Include**: Package ID, title, hypothesis summary, primary audience, path to `sigma/`, urgency/confidence notes.  
**Feedback loop**: Capture Hunt/DE outcomes so future packages and Sigma quality improve.

## Roles

| Role | Responsibility in this workflow |
|------|---------------------------------|
| **CTI analyst** | Owns steps 1–7; final authority on package quality, relevance, primary audience, and Sigma candidate fitness |
| **Agent / automation** | Assists extraction, ATT&CK mapping, hypothesis, short starters, Sigma candidates, assembly, QA |
| **Threat hunter** | Receives package + Sigma; runs/adapts rules for hunts; returns findings |
| **Detection engineer** | Receives package + Sigma; processes rules toward production detections under DE governance |

## Success criteria for a completed release

A hunter or detection engineer can:
1. Understand the hypothesized behavior (or detection opportunity) from the package alone  
2. Know which ATT&CK techniques and data sources apply  
3. See how the actor was observed using each TTP (with source context)  
4. Determine relevance (`affected_products` / asset classes) and ownership (`primary_audience`)  
5. Use short query starters for intent, and open `sigma/` to process formal rule candidates—without re-reading the source narrative  

## Out of scope

- Writing **production** (org-approved, deployed) detection rules or deploying them  
- Executing the hunt itself  
- Full SOC/NOC coordination or production D3FEND response procedures  
- Embedding full organization-specific data-source inventories inside packages  
- Inlining full Sigma YAML into the hunt package Markdown  

## Next

Prompts and agent specifications → **[prompts-and-agents.md](prompts-and-agents.md)**
