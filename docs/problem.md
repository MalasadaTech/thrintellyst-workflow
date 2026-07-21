# Problem Definition

## One-sentence problem

There is no established, open documentation for **building a hunt package from ingested CTI**, and there are no documented **prompts or agent designs** to automate that CTI-analyst workflow.

## Context

This project’s **primary inspiration** is Nick Tsamis’s Cyber Hawaii briefing (24 June 2026; not publicly released). Tsamis frames many cyber failures as **coordination and process gaps** across roles (intel, hunt, SOC, NOC), not solely tool gaps, and illustrates a structured intel-to-hunt chain using common languages such as ATT&CK, Sigma, and D3FEND—showing that narrative intel that does not survive the handoff is wasted effort.<sup>[[1]](sources.md#1-nick-tsamis--cyber-workforce-briefing-not-publicly-released)</sup>

When a cyber threat intelligence (CTI) analyst ingests intelligence—vendor reports, government advisories, open-source research, or internal collection—one operational outcome is enabling **proactive threat hunting** and **detection engineering**. That requires more than forwarding a PDF or pasting IOCs into a ticket. Hunters and detection engineers need a product they can turn into environment-specific queries, investigations, or detection starters.

Analyst1 names that product a **hunting package** (hunt package): an intelligence-informed starting point—not a finished detection rule—that bridges CTI and hunting.<sup>[[2]](sources.md#2-analyst1--threat-hunting-with-intelligence)</sup> This project keeps that core definition and **extends** the primary audience to detection engineering when the intel is better suited to detection work (or to both teams).

Separately, community efforts such as **HEARTH** (THOR Collective) show demand for **structured, shareable hunt hypotheses** aligned to frameworks like PEAK—but they do not define the CTI-side **hunt package authoring** process or agent prompts that produce those packages from raw intel.<sup>[[3]](sources.md#3-hearth-thor-collective--hunt-library-and-peak-alignment)</sup>

## Who is affected

| Role | Pain |
|------|------|
| **CTI analyst** | Manual, inconsistent conversion of reports into something hunters or DE will actually use; unclear package schema and quality bar |
| **Threat hunter** | Receives narrative or IOC lists instead of structured hypotheses, data sources, and behavioral patterns |
| **Detection engineer** | Weak lineage from intel → detection opportunity; re-derives TTPs and context from narrative reports |
| **SOC** | Cold-start investigations when hunt/DE outputs lack shared ATT&CK context and lineage |
| **Security leadership** | Intel investment does not reliably reduce dwell time or improve coordinated defense |

## What is missing today

1. **Process documentation**  
   - No widely adopted, open standard for *what belongs in a hunt package*  
   - No step-by-step CTI workflow from ingest → relevance judgment → package → handoff  

2. **Artifact definition**  
   - Ambiguity between: raw intel report, IOC feed item, detection rule, HEARTH-style hunt hypothesis, and Analyst1-style hunting package  
   - This project treats the **hunt package** as the CTI-authored operational product (per Analyst1), grounded in the structured-handoff practice that motivated the project (Tsamis) and compatible with structured hunt-library thinking (HEARTH/PEAK). Packages may target hunt, DE, or both.  

3. **Automation guidance**  
   - No published prompt library or agent role design for: relevance against org inventory, extraction of TTPs, hypothesis drafting, data-source mapping, suggested query logic, package QA, or recipient-facing formatting  
   - AI can accelerate translation only when the **process and schema are defined** first (Tsamis)<sup>[[1]](sources.md#1-nick-tsamis--cyber-workforce-briefing-not-publicly-released)</sup>  

## Problem statement (formal)

**CTI organizations lack a documented, repeatable method—and corresponding agent prompts—for converting ingested threat intelligence into hunt packages that hunters and/or detection engineers can use without re-deriving adversary context, behavioral observables, and starting query logic.**

Success for this repository means closing that gap with:

1. Clear problem and workflow documentation (this document and successors)  
2. An explicit **hunt package** schema and quality criteria, with citations to Tsamis (2026), Analyst1, and HEARTH/PEAK where concepts align  
3. A set of **prompts / agent specifications** that automate discrete steps of the CTI→hunt-package pipeline while keeping human review and ownership of operational outcomes  
4. A local **organization profile** for relevance judgment (products, asset classes)—kept separate from the package itself  

## In scope (this project)

- Documenting the CTI-analyst-centered workflow: ingest → relevance → structure → hunt package → handoff  
- Defining hunt package contents and acceptance criteria (including dual Hunt/DE audience as a project extension)  
- Maintaining a separate [organization profile](org-profile.md) for product/asset relevance (not embedded wholesale into every package)  
- Designing prompts and multi-agent patterns for package authoring assistance  
- Aligning vocabulary with ATT&CK (and, where useful, Sigma/D3FEND/PEAK) for machine- and human-readable packages  
- Generating a **Sigma sidecar** (candidates for Hunt and DE to process) indexed from the package—without inlining full YAML into the package body  
- Proper citation of all inspirational and definitional sources (see [sources.md](sources.md))  

## Out of scope (initially)

- Building a commercial TIP or SIEM product  
- Fully autonomous hunting, **production** detection deployment, or response without human oversight  
- Replacing HEARTH as a community hunt library (this project may *emit* packages compatible with hunt-library patterns, not supplant them)  
- Embedding full organization-specific telemetry inventories **inside** packages (packages use category-level data sources and placeholders; local mapping is the recipient’s contribution)  
- Embedding multi-page Sigma rule bodies inside the hunt package Markdown (rules live in a `sigma/` sidecar)  
- Full SOC/NOC coordination playbooks or production D3FEND response procedures (optional high-level COA *hints* in a package are allowed; ownership of response remains downstream)  

## Desired end state

A CTI analyst (or an agent under analyst supervision) can take a new intelligence item, judge relevance against the org profile, and produce a **complete release**: a citable hunt package (hypothesis, ATT&CK, behavioral observables, data sources, short query starters, context) **plus** a companion `sigma/` bundle of candidate rules that hunters and detection engineers can process—without rebuilding the intel analysis from a narrative PDF.

## Source index

Full bibliographic detail: [sources.md](sources.md).

| # | Source | Role in this problem statement |
|---|--------|--------------------------------|
| [1] | Tsamis, N. (2026, June 24), Cyber Hawaii — *not publicly released* | **Primary inspiration.** Structured intel product, role seams, AI-after-process |
| [2] | Analyst1, *Threat Hunting with Intelligence* | Defines hunting package and CTI↔hunt handoff |
| [3] | HEARTH / THOR Collective | Structured hunt artifacts and PEAK-oriented community practice |
