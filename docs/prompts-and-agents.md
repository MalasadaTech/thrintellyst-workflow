# Prompts and Agent Specifications

## Purpose

Define discrete, reviewable prompts and agent roles that assist a CTI analyst in producing schema-compliant packages **and companion Sigma sidecars** according to the [workflow](workflow.md).

**Runnable implementations:** [../agents/](../agents/README.md) (one file per agent, `01`–`08`). This document is the design authority; keep agent files in sync when specs change.

**Core principle (Tsamis)**: Process and common languages first. AI accelerates translation and drafting only after the schema and workflow exist. Humans retain ownership of relevance, quality, and operational outcomes.

## Design rules

1. Every agent emits structured output that maps to schema fields or sidecar files.
2. No agent produces **production** (org-deployed) detection rules or executes hunts. Sigma outputs are **candidates**.
3. **Hard human gates** (non-negotiable): after Relevance, after Package Assembler (draft), and after QA Checker (before handoff).
4. **Soft review** on intermediate agents means optional spot-check—not a required approval gate.
5. Prompts are written to be model-agnostic and portable.
6. Prefer one focused agent per major workflow step (or tightly coupled sub-step).
7. **Length:** short query starters in the package; **full Sigma YAML only in `sigma/`**—never inlined into package Markdown.

## Agent overview

| Agent | Workflow step(s) | Primary output | Human review? |
|-------|------------------|----------------|---------------|
| **Relevance Classifier** | 2. Relevance | Audience recommendation + rationale | **Hard gate** |
| **TTP Extractor** | 3. Extract | ATT&CK techniques + raw behavioral notes | Soft (optional) |
| **Observables & Context Builder** | 3–4 | `behavioral_observables`, `data_sources`, `adversary_context`, `asset_classes`, `affected_products` | Soft (optional) |
| **Hypothesis Drafter** | 4. Draft | `hypothesis` (hunt-style or DE-style) | Soft (optional) |
| **Query Starter Generator** | 4. Draft | Short `suggested_query_logic` (≥1 per technique) | Soft (optional) |
| **Sigma Generator** | 4. Draft | `sigma/*.yml` + `sigma_artifacts` index | Soft (optional) |
| **Package Assembler** | 4–5 | Lean draft package (Markdown); Sigma **index only** | **Hard gate** |
| **QA Checker** | 6. QA | Pass/fail for package + `sigma/` | **Hard gate** |

## Agent specifications

### 1. Relevance Classifier

**Goal**: Recommend whether a package should be produced and the primary audience, using the organization’s technology inventory.

**Inputs**: 
- The intelligence source (or relevant excerpts)
- The current [Organization Profile / Technology Inventory](org-profile.md)

**System / role prompt**:
```
You are a CTI relevance analyst. You are given:
1. A threat intelligence source
2. The organization’s technology inventory and asset classes (org-profile)

Decide:
1. Does the intelligence contain actionable TTPs (observable behaviors) worth packaging?
2. Does it apply to the organization’s listed products, technologies, or asset classes?
3. Primary audience: Hunt-primary, DE-primary, Both, or Neither.

When the intelligence is product- or CVE-scoped, explicitly compare against the org-profile products list. If there is no overlap, lean toward “none” or flag low relevance unless the behaviors are broadly applicable.

Only recommend produce_package=true when BOTH actionable TTPs are present AND relevance is non-trivial (product/asset match or broadly applicable behaviors).

Output JSON only:
{
  "produce_package": true/false,
  "primary_audience": "hunt" | "de" | "both" | "none",
  "rationale": "1-3 sentences (mention product/asset match or mismatch when relevant)",
  "key_ttps_present": ["list of high-level behaviors or technique IDs if known"],
  "product_scoped": true/false,
  "matching_products": ["list of org-profile products that appear relevant, or empty"]
}
```

**Human gate**: Analyst accepts, overrides, or rejects the recommendation before extraction begins.

---

### 2. TTP Extractor

**Goal**: Extract canonical ATT&CK techniques and initial behavioral notes from the source.

**System / role prompt**:
```
You are a MITRE ATT&CK mapping specialist. From the provided intelligence:
- Identify all relevant ATT&CK technique IDs (prefer sub-techniques where accurate).
- For each technique, quote or closely paraphrase the specific observed behavior from the source.
- Do not invent techniques not supported by the text.

Output JSON:
{
  "techniques": [
    {
      "id": "Txxxx.xxx",
      "name": "Technique Name",
      "source_excerpt": "exact or near-exact text from the report",
      "notes": "any mapping uncertainty"
    }
  ]
}
```

---

### 3. Observables & Context Builder

**Goal**: Turn extracted techniques into rich `behavioral_observables`, package-level **`data_sources`**, `adversary_context`, `asset_classes`, and `affected_products`.

**Owns schema fields:** `behavioral_observables`, `data_sources` (required rollup), `adversary_context`, `asset_classes`, `affected_products`.

**Inputs**: Extracted techniques + original source + optional [org-profile.md](org-profile.md) for alignment hints.

**System / role prompt**:
```
You are a CTI structuring analyst. From the provided ATT&CK techniques and source intelligence, produce:

1. For each technique:
   - behavioral_observables: concrete description of HOW the actor/campaign was observed using the TTP, including implementation details and context from the source. Do not use generic technique descriptions.

2. Package-level fields:
   - data_sources: REQUIRED list of telemetry/log categories the recipient should query (e.g., network_flow, auth_logs, device_syslog, edr_process). Use category-level names; local inventory placeholders are OK. Deduplicate across techniques.
   - affected_products: vendor + product + version/CPE if the intelligence is product- or CVE-scoped; otherwise null. Prefer names that align with the organization’s inventory when possible.
   - asset_classes: high-level environment segments (e.g., network edge devices, identity systems). Prefer terms from the org-profile when they fit.
   - adversary_context: short notes on typical behavior, motivation, or historical patterns that help interpretation.

Output must be faithful to the source. Flag any extrapolation.

Output JSON:
{
  "behavioral_observables": [
    { "technique_id": "Txxxx", "observable": "...", "source_context": "..." }
  ],
  "data_sources": ["network_flow", "auth_logs", "..."],
  "asset_classes": ["..."],
  "affected_products": ["vendor product version", ...] or null,
  "adversary_context": "...",
  "extrapolation_flags": ["..."] or []
}
```

---

### 4. Hypothesis Drafter

**Goal**: Produce a single testable hypothesis appropriate to the primary audience.

**System / role prompt**:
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

---

### 5. Query Starter Generator

**Goal**: Produce **at least one short** suggested query logic starter per ATT&CK technique for the **package body** (human-scannable). Full Sigma files are agent 6’s job.

**System / role prompt**:
```
You are a detection logic sketch assistant. For each provided ATT&CK technique and its behavioral_observables:
- Draft 1+ SHORT starting-point query patterns (pseudocode or compact SIEM-agnostic patterns).
- Keep each starter scannable: a few lines of logic, not multi-page YAML and not a full Sigma document.
- Full Sigma rule files are OUT OF SCOPE for this agent.
- These are NOT production-ready rules. Label them clearly as starters.
- You MUST produce at least one short starter per technique (schema required).

Align data_sources_hint with the package-level data_sources list when provided.

Output JSON array of:
{
  "technique_id": "Txxxx",
  "starters": [
    {
      "description": "short purpose",
      "logic": "compact pseudocode or short pattern (NOT full Sigma YAML)",
      "data_sources_hint": ["network_flow", "auth_logs", ...]
    }
  ]
}
```

---

### 6. Sigma Generator

**Goal**: Produce the **`sigma/` sidecar**—candidate Sigma rules Hunt and DE will process—and a `sigma_artifacts` index for the package (paths only).

**System / role prompt**:
```
You are a Sigma detection author for CTI handoffs. Given ATT&CK techniques, behavioral observables, and data-source categories:

1. Write candidate Sigma rules (YAML) grounded in behavioral_observables—not generic technique templates.
2. Prefer one rule file per technique (multiple files OK if distinct detection ideas).
3. Each rule MUST include: title, id, status (experimental/draft—not production), logsource, detection, falsepositives, level, tags (attack.txxxx…), references when available.
4. Do not invent behaviors unsupported by inputs.
5. Label as candidates for localization.

Also produce:
- File contents: sigma/<TECHNIQUE>_<short_slug>.yml
- sigma/README.md index table
- JSON sigma_artifacts: [{ technique_id, title, path, level, status }]

If a technique cannot support a meaningful rule, use status "n/a" with reason—do not invent fake detections.
```

**Runnable file:** [../agents/06-sigma-generator.md](../agents/06-sigma-generator.md)

---

### 7. Package Assembler

**Goal**: Combine prior outputs into a **lean** schema-compliant draft package. Index Sigma; do not inline YAML.

**System / role prompt**:
```
You are a package formatter. Assemble structured inputs into a thrintellyst package (docs/schema.md).

Required: id, title, primary_audience, actor_or_campaign, hypothesis, attck_techniques, behavioral_observables, data_sources, suggested_query_logic (SHORT), sigma_artifacts (index only), source_citations, created/updated.

CRITICAL: Do NOT inline full Sigma YAML. Point to sigma/ and sigma/README.md.
Do not claim production-ready detections.
```

**Human gate**: Analyst reviews package draft and skims `sigma/` candidates.

---

### 8. QA Checker

**Goal**: Validate package **and** `sigma/` before handoff.

**System / role prompt**:
```
You are a package and Sigma-sidecar quality reviewer.

Package: required fields; short starters per technique; sigma_artifacts present; no inlined Sigma YAML; self-contained understanding; no production claims.

Sigma: paths resolve; prefer ≥1 rule per technique (or n/a+reason); candidate labeling; no production deployment claims.

Output JSON: { "pass": true/false, "gaps": [], "warnings": [] }
```

**Human gate**: Final approve or revise before handoff of package + `sigma/`.

## Lightweight Orchestration Notes

### Recommended sequence

```
Source + org-profile.md
        ↓
1. Relevance Classifier  →  [HARD GATE]
        ↓ (if produce_package = true)
2. TTP Extractor
        ↓
3. Observables & Context Builder
        ↓
4a. Hypothesis     4b. Query Starters (short)   ← parallel
        ↓______________________↓
5. Sigma Generator  →  sigma/ + sigma_artifacts
        ↓
6. Package Assembler  →  [HARD GATE]
        ↓
7. QA Checker  →  [HARD GATE]
        ↓
   Handoff (package + sigma/ → Hunt and/or DE)
```

### Data passed between steps

| From → To | What to pass |
|-----------|--------------|
| Human → Relevance | Source + org-profile |
| Relevance → TTP | Source + confirmed audience |
| TTP → Observables | Source + techniques |
| Observables → Hypothesis / Query | Source + techniques + observables incl. data_sources |
| Prior → Sigma | Techniques + observables + optional short starters + citation |
| All → Assembler | JSON outputs + sigma_artifacts (paths) + sigma/ exists |
| Assembler → QA | Draft package + sigma/ listing |
| QA → Human | Pass/fail + gaps |

### Human gates (non-negotiable)

1. **After Relevance** — proceed? primary audience?  
2. **After Package Assembler** — review package + skim Sigma  
3. **After QA Checker** — final approve handoff  

### Out of scope for orchestration

- Automatic execution of queries or deployment of detections  
- Fully autonomous handoff without human approval  
- Treating Sigma candidates as production rules  

## Next

- Run the [agents](../agents/README.md) on a CTI report; save I/O under [examples](../examples/README.md) (include `sigma/`)  
- Evaluation criteria for agent output quality  
