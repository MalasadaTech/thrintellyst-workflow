# CTI → Hunt Package Workflow

## Purpose

Step-by-step process a CTI analyst (or supervised agent) follows to turn ingested threat intelligence into a complete package that conforms to the [schema](schema.md).

**Produce a package when the intelligence has actionable TTPs *and* passes relevance** (Hunt-primary, DE-primary, or Both). Do not produce a full package for pure IOCs, no-TTP items, or content with no meaningful overlap to the [organization profile](org-profile.md)—route those elsewhere (e.g., IOC blocklists, vulnerability management).

The primary audience may be Threat Hunting, Detection Engineering (DE), or both. Downstream execution of hunts or production of finished detection rules remains out of scope (see Tsamis for the fuller operational chain).

Grounded in:
- Tsamis structured intel-to-hunt handoff<sup>[[1]](sources.md#1-nick-tsamis--cyber-workforce-briefing-not-publicly-released)</sup>
- Analyst1 hunting-package definition<sup>[[2]](sources.md#2-analyst1--threat-hunting-with-intelligence)</sup>
- HEARTH/PEAK hypothesis patterns<sup>[[3]](sources.md#3-hearth-thor-collective--hunt-library-and-peak-alignment)</sup>

## High-level flow

```
Ingest → Relevance → Extract & Structure → Draft Package → QA → Handoff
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

### 4. Draft the package
**Action**: Populate every Required schema field and as many Recommended fields as the source supports.  
Key artifacts produced in this step:
- **primary_audience** (`hunt` | `de` | `both`)
- **Hypothesis** (required). Hunt-primary / both: strong “should/will” language. DE-primary: lighter “could” formulation is acceptable.
- **Behavioral observables** that capture observed usage + source context for each TTP
- **data_sources** (required) — rolled up from extraction / observables work
- **Suggested query logic** starters (required; portable where possible; not finished rules). **At least one starter per ATT&CK technique**.
- `affected_products` when the intel is product- or CVE-scoped
- Optional high-level **recommended_coas** hints only—not full response playbooks
**Output**: Draft package conforming to [schema.md](schema.md).

### 5. Quality assurance
**Checklist** (must pass before handoff):
- [ ] All Required fields present and non-empty
- [ ] `primary_audience` set
- [ ] Hypothesis is present and appropriate to the primary audience (strong or “could” form)
- [ ] ATT&CK IDs are canonical
- [ ] Behavioral observables describe *how* the TTP was observed, with source context
- [ ] `data_sources` present (category-level OK)
- [ ] At least one suggested query logic starter **per** technique (**required**)
- [ ] `affected_products` populated if source is CVE/product-specific
- [ ] Source citations complete and traceable
- [ ] Package is self-contained (recipient does not need the original PDF)
- [ ] No finished detection rules masquerading as suggested logic
- [ ] If `recommended_coas` present: high-level hints only, not full runbooks
**Action**: Revise or reject. Human review remains mandatory even when agents assist.

### 6. Handoff
**Action**: Deliver the package to the appropriate team(s) via the agreed channel (ticket, TIP object, shared repo, etc.).
- Threat Hunting (hunt-primary or both)
- Detection Engineering (DE-primary or both)

**Include**: Package ID, title, hypothesis summary, primary audience, and any urgency/confidence notes.  
**Feedback loop**: Capture questions or outcomes from Hunt or DE so future packages improve and confirmed activity can update adversary profiles.

## Roles

| Role | Responsibility in this workflow |
|------|---------------------------------|
| **CTI analyst** | Owns steps 1–6; final authority on package quality, relevance, and primary audience |
| **Agent / automation** | Assists extraction, ATT&CK mapping, hypothesis drafting, query starters, and formatting (after process is defined) |
| **Threat hunter** | Receives hunt-primary (or shared) packages; develops environment-specific queries; returns findings |
| **Detection engineer** | Receives DE-primary (or shared) packages; uses structured content and query starters to develop or tune detections |

## Success criteria for a completed package

A hunter or detection engineer can open the package and immediately:
1. Understand the hypothesized behavior (or detection opportunity)
2. Know which ATT&CK techniques and data sources apply
3. See how the actor was observed using each TTP (with source context)
4. Determine whether the package is relevant to their environment (`affected_products` / asset classes) and who owns next action (`primary_audience`)
5. Begin writing or adapting queries / detection logic without re-reading the source narrative

## Out of scope

- Writing production detection rules or deploying them
- Executing the hunt itself
- Full SOC/NOC coordination or production D3FEND response procedures (package may carry optional high-level COA hints only)
- Embedding full organization-specific data-source inventories inside packages (use [org-profile.md](org-profile.md) for relevance; packages use category-level sources)

## Next

Prompts and agent specifications → **[prompts-and-agents.md](prompts-and-agents.md)**
