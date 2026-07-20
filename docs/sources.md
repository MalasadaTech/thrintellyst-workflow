# Sources and Citations

This project was inspired first by a conference briefing by Nick Tsamis. It is further informed by published CTI and threat-hunting guidance (Analyst1) and community hunt-library practice (HEARTH). Citations below are the authoritative references for claims made in the project documentation. Primary sources are listed in **inspiration order**.

## Primary sources

### 1. Nick Tsamis — Cyber Workforce briefing (not publicly released)

| Field | Value |
|-------|--------|
| **Presenter** | Nick Tsamis, President, Relevant Tech Group |
| **Title** | Same Game, Different Positions: Aligning Your Cybersecurity Team's Bench Depth |
| **Event** | Cyber Hawaii Annual Cybersecurity Conference |
| **Date delivered** | **24 June 2026** |
| **Event dates** | 23–24 June 2026 |
| **Public release** | **No.** This briefing was not publicly released. |
| **Local file (gitignored)** | `CyberWorkforce-WorkingTogether.pdf` (kept locally; not committed) |

**Citation (conference presentation, unpublished)**

> Tsamis, N. (2026, June 24). *Same Game, Different Positions: Aligning Your Cybersecurity Team's Bench Depth* [Conference presentation]. Cyber Hawaii Annual Cybersecurity Conference, Hawaiʻi, USA. Not publicly released. Local copy (not in version control): `CyberWorkforce-WorkingTogether.pdf`.

**Role in this project**

**Primary inspiration.** This project started from Tsamis’s briefing and its emphasis on coordinated cyber team handoffs.

**Why it matters**

The briefing argues that many cyber failures are **coordination and handoff problems**, not only tooling gaps. Across Threat Intel Analyst, Threat Hunter, SOC Analyst, and NOC Engineer roles, narrative intel that does not survive the handoff is wasted effort. Tsamis models an intel-to-hunt workflow (illustrated with Salt Typhoon / CISA advisory material) that depends on:

- **structured intel products** (actor, ATT&CK techniques, asset class, observed behaviors, data sources)—not free-form “go hunt for X” messages  
- a **testable hunt hypothesis** grounded in adversary behavior  
- portable detection expressions (e.g., Sigma) tagged to ATT&CK  
- clean handoffs to SOC/NOC with confidence, recommended courses of action, and named evidence sources  
- shared lexicons such as **MITRE ATT&CK** and **MITRE D3FEND**

On AI, the briefing positions models as **communication and execution enablers only after process and common languages exist**—e.g., translating narrative reports into ATT&CK-tagged TTPs, drafting Sigma candidates, summarizing hunt findings—while humans retain ownership of outcomes.

---

### 2. Analyst1 — Threat Hunting with Intelligence

| Field | Value |
|-------|--------|
| **Title** | Threat Hunting with Intelligence |
| **Publisher** | Analyst1 |
| **Type** | Cyberpedia article (web) |
| **URL** | https://analyst1.com/cyberpedia/threat-hunting-with-intelligence/ |
| **Accessed** | 2026-07-19 |

**Why it matters for this project**

Analyst1 describes the **hunting package** (also “hunt package”) as the intelligence product that operationalizes the connection between the CTI program and the threat hunting function. Per Analyst1, a hunting package for a specific adversary or campaign includes:

- relevant MITRE ATT&CK technique mappings  
- behavioral indicators that reflect TTP patterns observable in telemetry  
- suggested query logic in the language used by the SIEM or EDR platform  
- context about the adversary’s typical behavior to help hunters interpret findings  

Analyst1 also states that hunting packages are **not** finished detection rules; they are intelligence-informed starting points that hunters develop into environment-specific queries. The CTI team contributes adversary knowledge and behavioral context; the hunting team contributes environmental expertise and query development skill.

Related Analyst1 framing (intelligence packages that translate adversary knowledge into hunt hypotheses and supporting queries) appears in:

- Analyst1, *Intelligence-Led Security*, https://analyst1.com/cyberpedia/intelligence-led-security/

---

### 3. HEARTH (THOR Collective) — Hunt library and PEAK alignment

| Field | Value |
|-------|--------|
| **Name** | HEARTH — Hunting Exchange And Research Threat Hub |
| **Maintainers** | THOR Collective |
| **Introducing article** | Marrone, S., Proehl, L., & Grageda, J. (2025, March 13). *Introducing HEARTH: A Community-Driven Threat Hunting Repository*. THOR Collective Dispatch. https://dispatch.thorcollective.com/p/introducing-hearth |
| **Repository / hub** | https://github.com/THORCollective/HEARTH · https://hearth.thorcollective.com/ |
| **Accessed** | 2026-07-19 |

**Why it matters for this project**

HEARTH is a community-driven repository of threat hunting ideas and hypotheses using a standard submission template. Hunts are organized in alignment with the **PEAK Threat Hunting Framework** (Prepare, Execute, Act with Knowledge) and categorized (e.g., hypothesis-driven, baseline, model-assisted). HEARTH informs how this project thinks about **structured, shareable hunt artifacts**—not a vendor product, but a shape for hypotheses and hunt documentation that agents might help produce.

PEAK-related background (for PEAK itself, not HEARTH-authored):

- Splunk PEAK Threat Hunting Framework overview (industry reference for PEAK lifecycle language)  
- THOR Collective Dispatch, *The PEAK Threat Hunting Template You'll Wish You Had Sooner* (2025): https://dispatch.thorcollective.com/p/the-peak-threat-hunting-template  

---

## Supporting frameworks referenced by sources

These are not “this project’s” publications but appear in the primary sources and are used as shared language:

| Framework | Role in the workflow | Reference |
|-----------|----------------------|-----------|
| **MITRE ATT&CK** | Common adversary technique vocabulary for intel products, hypotheses, detections, and handoffs | https://attack.mitre.org/ |
| **MITRE D3FEND** | Defender countermeasure mapping (emphasized in Tsamis briefing for response/COA language) | https://d3fend.mitre.org/ |
| **Sigma** | Portable detection-as-code patterns (used in Tsamis briefing hunt-execution example) | https://github.com/SigmaHQ/sigma |
| **PEAK** | Hunt lifecycle framing used by HEARTH (Prepare, Execute, Act with Knowledge) | See HEARTH / Splunk PEAK materials above |

---

## How to cite this repository’s documentation

When documenting derived process or prompts in this repo, prefer:

1. **Inline attribution** to the source that introduced the concept (e.g., structured intel handoff → Tsamis 2026; “hunt package” → Analyst1; PEAK-aligned hunt template patterns → HEARTH).  
2. **This sources file** for full bibliographic detail. Primary sources are ordered by **project inspiration** (Tsamis first).  
3. For the Tsamis briefing, always note **date delivered (24 June 2026)**, **venue (Cyber Hawaii Annual Cybersecurity Conference)**, and **not publicly released**. The local PDF is gitignored and is not a public distribution channel.  
4. Label **project extensions** clearly when documenting fields not present in the primary sources (e.g., dual Hunt/DE audience, `affected_products` as effectively required for CVE-scoped intel).
