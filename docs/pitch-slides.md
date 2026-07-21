# PowerPoint copy deck — thrintellyst-workflow

**Title:** thrintellyst-workflow: Structured Handoffs for Intel-Driven Defense  
**Source narrative:** [pitch.md](pitch.md)

How to use: for each slide, copy **On slide** into the slide body (title + bullets). Copy **Presenter notes** into PowerPoint’s Notes pane (View → Notes). Keep on-slide text short; notes carry the story.

Suggested length: ~12–15 minutes for all slides; cut slides 6–7 or 10 if short on time.

---

## Slide 1 — Title

### On slide

**Title:** thrintellyst-workflow  
**Subtitle:** Structured Handoffs for Intel-Driven Defense

Optional footer line:  
From CTI ingest → schema-complete hunt packages for Hunt & Detection Engineering

### Presenter notes

Open with the problem, not the repo name.  
“Intel often dies between teams. This project defines the handoff product and a repeatable, agent-assisted way to produce it.”  
Mention you will show a real worked example, not only theory.  
If leadership is in the room: this is process and quality—not a request for a new SIEM.

---

## Slide 2 — One-line promise

### On slide

**Title:** The promise

A documented, agent-assisted workflow that turns ingested CTI into a **schema-complete hunt package** hunters and detection engineers can open and use **immediately**.

### Presenter notes

Pause after reading the promise once.  
Emphasize three words: **documented** (process exists), **agent-assisted** (AI helps, humans decide), **schema-complete** (not a freeform summary).  
“Immediately” means they don’t re-read the full narrative PDF to start work—not that detections auto-deploy.

---

## Slide 3 — The problem

### On slide

**Title:** CTI often dies in the handoff

- Forward a PDF or blog → recipients re-analyze from scratch  
- IOC lists without behavior, data sources, or a testable hypothesis  
- “Someone should hunt this” → no owner, no quality bar  
- CTI, Hunt, and DE each rework the same report  

**Bottom line:** Coordination and process gaps—not only missing tools

### Presenter notes

Walk left-to-right through the failure modes; ask if any match their org.  
Avoid blaming people: the system rewards “shared the link” over “shipped a product.”  
Bridge: more feeds and freestyle AI summaries don’t fix an undefined handoff.

---

## Slide 4 — Who feels the pain

### On slide

**Title:** Who pays the cost

| Role | Pain |
|------|------|
| CTI | Effort doesn’t convert to action |
| Threat hunter | Cold start; wrong logs; re-reads sources |
| Detection eng. | Weak intel → detection lineage |
| Leadership | Hard to connect intel spend to lower dwell |

### Presenter notes

Pick one row that matches the audience (e.g., hunters if briefing the SOC).  
Leadership line: this is about making intel investment *operationally legible*, not vanity metrics.  
Transition: “We need a defined product for the handoff—not another channel.”

---

## Slide 5 — What a hunt package is

### On slide

**Title:** The hunt package

**Is**
- Hypothesis (testable)  
- ATT&CK techniques  
- Behavioral observables (how TTPs were used)  
- Data sources + **short** query starters  
- Index to companion **`sigma/`** candidates  
- Context, citations, primary audience  

**Is not**
- Finished **production** detections  
- Full YAML dumped into the package  
- Raw IOC dump / full IR runbook  

**Outcome:** Hunt and/or DE start work without re-reading the source narrative—then process Sigma

### Presenter notes

Anchor to Analyst1’s “hunting package” idea if useful—intelligence-informed starting points, not finished rules.  
This project extends audience to DE as well as Hunt.  
Short starters are *skeletons* in the package; full Sigma lives in `sigma/` for Hunt/DE to process and localize.

---

## Slide 6 — The workflow

### On slide

**Title:** CTI → package pipeline

```
Ingest → Relevance → Extract → Draft (starters + Sigma) → QA → Handoff
```

- Relevance uses a local **org profile** (products / asset classes)  
- **Hard human gates:** relevance · draft review · final QA  
- Short starters in package · full Sigma in `sigma/` sidecar  
- Agents assist steps; humans own outcomes  

### Presenter notes

Draw or point to the three hard gates—these are non-negotiable.  
Org profile stays *out* of every package body; it drives “is this relevant to us?”  
If produce_package = false, stop—don’t generate noise packages.  
Sigma candidates go to Hunt and DE for processing—not as production deploys.

---

## Slide 7 — Agents at a glance

### On slide

**Title:** Eight agents, three hard gates

| # | Agent | Gate |
|---|--------|------|
| 01 | Relevance Classifier | **Hard** |
| 02 | TTP Extractor | Soft |
| 03 | Observables & Context | Soft |
| 04 | Hypothesis Drafter | Soft |
| 05 | Query Starter (short) | Soft |
| 06 | Sigma Generator → `sigma/` | Soft |
| 07 | Package Assembler | **Hard** |
| 08 | QA Checker | **Hard** |

**Rule:** No autonomous hunting · Sigma = candidates, not production

### Presenter notes

Soft = optional spot-check; hard = must stop for a human.  
04 and 05 can run in parallel; 06 formalizes Sigma after short starters.  
Package stays lean—full YAML lives in `sigma/`.  
Reassure skeptics: AI accelerates structure; analysts remain accountable.

---

## Slide 8 — Why this works

### On slide

**Title:** Design principles

1. **Process before AI** — schema & workflow first  
2. **Shared language** — ATT&CK, telemetry categories, citations  
3. **One extraction, two consumers** — Hunt, DE, or both  
4. **Real quality bar** — short starters + Sigma sidecar + QA  
5. **Low lock-in** — portable prompts & Sigma; no SIEM/TIP replacement required  

### Presenter notes

Expand #1 with Tsamis-inspired framing if appropriate: models shine when anchored to a structure; unstructured “summarize this PDF” is not a handoff.  
#3 is the efficiency play: CTI does structured work once.  
#5: adopt as practice even before building orchestration scripts.

---

## Slide 9 — Proof: HP-2026-001

### On slide

**Title:** Worked example — HP-2026-001

**Source:** eSentire TRU — TAG-150 / DinDoor / DenoRAT / NightshadeC2 (public, TLP:CLEAR)

| Output | Result |
|--------|--------|
| Relevance | Produce package · audience **both** |
| Package | Full schema handoff (hypothesis → queries) |
| QA | **Pass** (gaps empty; honest warnings logged) |

**Repo path:** `examples/HP-2026-001/`

### Presenter notes

This is not a demo toy—it’s a full agent trail through the package (HP-2026-001 may predate the Sigma sidecar; new runs include `sigma/`).  
Story arc: ClickFix → Deno abuse → persistence → C2 → reflective load—packaged as observables and starters.  
Mention warnings on purpose (no org-profile filled; capability vs observed; starters need localization)—builds trust.

---

## Slide 10 — Before vs after

### On slide

**Title:** Same intel, different handoff

| Without workflow | With thrintellyst |
|------------------|-------------------|
| Forward blog URL | Package ID + structured fields |
| “Hunt for TAG-150” | Observable attack chain in telemetry terms |
| IOC paste | Data sources + per-technique query starters |
| Unclear owner | `primary_audience: both` |
| Unknown quality | Human gates + QA pass |

### Presenter notes

Read one row aloud and pause—usually “Forward blog URL vs package ID” lands.  
Invite Hunt/DE in the room: “Which column do you receive today?”  
Transition to value: consistency and speed, not heroics.

---

## Slide 11 — Organizational value

### On slide

**Title:** What success looks like

**Outcomes**
- Faster intel → first Hunt/DE action  
- Consistent handoff quality  
- Clear lineage: source → package → finding / detection candidate  
- Less duplicated re-analysis  

**Pilot metrics**
- % priority CTI → package in N hours  
- % pass QA first time  
- “Started without re-reading full source?” (Hunt/DE)  
- Packages that seed hunts or detections  

### Presenter notes

Don’t overclaim dwell-time reduction on day one—offer *leading* metrics from the pilot.  
“Started without re-reading” is the purest test of handoff survival.  
Tie back to leadership: intel spend becomes a pipeline with measurable output.

---

## Slide 12 — Non-goals

### On slide

**Title:** What this is not

- Not a new SIEM, TIP, or SOAR product  
- Not fully autonomous hunting  
- Not auto-deployed production detections  
- Not a replacement for community hunt libraries (e.g. HEARTH)  
- Not a substitute for local telemetry expertise  

### Presenter notes

Short slide—read bullets and move on.  
Preempts “so you’re replacing our stack?” and “will AI hunt for us?”  
Scope control protects the pilot from feature creep.

---

## Slide 13 — Adoption path

### On slide

**Title:** How to adopt

**Phase 0 — Pilot (1–2 weeks)**  
Fill org-profile · Run 3–5 CTI items · Compare freeform vs package  

**Phase 1 — Embed**  
Schema in tickets/TIP · QA + human approval required · Hunt/DE feedback loop  

**Phase 2 — Scale**  
Light orchestration · Evaluation criteria · Package library + metrics  

### Presenter notes

Phase 0 needs almost no budget—time and a partner on Hunt or DE.  
Start with public/TLP:CLEAR sources if policy is sensitive.  
Phase 1 is where culture changes: “PDF forwarded” is no longer “done.”

---

## Slide 14 — The ask

### On slide

**Title:** The ask

1. Named owners: **CTI lead** + **Hunt and/or DE partner**  
2. Commitment to pilot **3–5 packages**  
3. Agreement: **forwarding a PDF is not the handoff standard**  

**Promise again:**  
A documented, agent-assisted workflow that turns ingested CTI into a schema-complete hunt package hunters and detection engineers can open and use immediately.

### Presenter notes

Be explicit about time: a few packages, not a multi-year program.  
Ask for a decision date on the pilot.  
Close on the promise; optional: “Seams are where threats thrive—this closes the CTI→Hunt/DE seam.”  
Offer demo of HP-2026-001 folder live if time allows.

---

## Slide 15 — Backup / appendix (optional)

### On slide

**Title:** Where to go next

| Resource | Purpose |
|----------|---------|
| `docs/pitch.md` | Full written pitch |
| `docs/schema.md` | Package field definitions |
| `docs/workflow.md` | Step-by-step process |
| `agents/` | Runnable prompts 01–08 (incl. Sigma) |
| `examples/HP-2026-001/` | Full worked run |
| `docs/sources.md` | Citations (Tsamis, Analyst1, HEARTH) |

### Presenter notes

Use only if asked “where’s the detail?” or in appendix.  
For external audiences: Tsamis briefing is not publicly released—cite carefully (date/venue only as documented).  
For internal audiences: walk the example folder structure on a second screen.

---

## Deck assembly tips

| Tip | Detail |
|-----|--------|
| Theme | Dark or light is fine; keep tables readable |
| Density | Prefer 4–6 bullets max; move detail to notes |
| Visuals | Slide 6 = simple chevron process; Slide 10 = two-column contrast |
| Timing | ~1 min/slide average; spend more on 3, 5, 9–10, 14 |
| Handout | Share `docs/pitch.md` + link to `examples/HP-2026-001/` after |
