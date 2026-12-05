# Moniepoint GTM Systems OS

An evidence-led GTM Engineering project exploring how business intelligence, Ideal Customer Profile (ICP) research, buying signals, company enrichment, Clay workbooks, n8n workflows and HubSpot lifecycle automation can support customer acquisition for Moniepoint Business Banking and Payments in Nigeria.

**Market:** Nigeria  
**Product Focus:** Business banking, merchant payments, collections and settlements[cite: 9]  
**Primary Campaign Cohort:** FMCG distributors, petrol station networks and retail chains/supermarkets[cite: 9]  
**Project Status:** ICP and signal research, two-table Clay workbook, HubSpot account import/MQL workflow and n8n to Google Sheets qualification sync implemented and tested; full 50-row idempotency check, playbook and final capstone documentation in progress

## Project Overview

The objective is to design and progressively implement an integrated GTM intelligence and execution system for identifying, researching, qualifying and prioritising businesses with potential banking and payment needs[cite: 5, 8].

The system connects market research, account intelligence, observable business developments, company and contact enrichment, qualification workflows, Google Sheets sync and CRM automation to produce evidence-backed prospect recommendations and structured sales preparation[cite: 5, 6, 7, 8].

The project is organised around:

- Market and ICP research
- Segment-specific business qualification
- Buying-signal identification and verification
- Company and source enrichment
- Account prioritisation and routing
- Decision-maker and buying-committee research
- CRM integration and lifecycle management
- Workflow automation and sheet sync
- Prospect preparation and human review[cite: 5, 6, 7, 8]

The architecture separates ICP qualification from buying-signal detection. A business must first meet the applicable ICP requirements before its buying signals influence account prioritisation[cite: 8].

## ICP and Campaign Scope

The market research process investigates a broad range of Nigerian business sectors to identify commercially relevant opportunities for Moniepoint[cite: 9].

The approved ICP defines seven segments across three priority classifications[cite: 8, 9].

| Priority  | Approved Segments                              |
| --------- | ---------------------------------------------- | ------------ |
| Primary   | FMCG distributors and wholesalers              |
| Primary   | Petrol station networks                        |
| Primary   | Retail chains and supermarkets                 |
| Secondary | Quick-service restaurant groups                |
| Secondary | Pharmacy chains                                |
| Emerging  | Logistics and haulage businesses               |
| Emerging  | Specialised healthcare and diagnostic networks | [cite: 8, 9] |

The primary campaign cohort consists of the three primary segments. Secondary and emerging segments remain within the approved research universe but are not automatically included in the primary campaign[cite: 8].

The project distinguishes between:

- **ICP fit:** Whether a business meets the applicable customer qualification criteria.
- **Buying signals:** Observable developments that may indicate a relevant commercial opportunity.
- **Prioritisation:** How qualified accounts are ranked using their evidence, signals and commercial relevance.
- **Contact readiness:** Whether sufficient company and decision-maker information exists to prepare a prospect for human review[cite: 8].

A missing public buying signal does not automatically disqualify an otherwise qualified business[cite: 8].

## Buying-Signal Framework

The preferred buying signal is **FINANCE_RECRUITMENT**, with **MULTI_BRANCH_EXPANSION** as a supporting signal[cite: 8].

The workflow investigates finance and treasury recruitment as a potential indicator of changing financial-management requirements, organisational complexity or investment in financial controls[cite: 8].

Expansion is treated as supporting context. New branches, stations, depots and outlets may increase the relevance of a finance recruitment signal, but expansion alone does not establish purchasing intent[cite: 8, 10].

Signal detection, evidence verification, confidence assessment and account routing are treated as separate steps[cite: 8].

## System Capabilities

The system extends from Python research automation into an integrated GTM enrichment, qualification, routing, sheet sync and CRM lifecycle workflow[cite: 5, 6, 7, 8].

The system connects:

1. **Market and ICP Intelligence:** Identify commercially relevant business segments and define evidence-backed account qualification criteria[cite: 8, 9].
2. **Buying-Signal Intelligence:** Detect and assess observable business developments, including finance recruitment and multi-branch expansion[cite: 8, 10].
3. **Company Enrichment:** Build structured company records using public business information and Clay enrichment[cite: 8].
4. **Account Qualification:** Evaluate businesses against the approved ICP, applicable segment requirements and exclusion criteria[cite: 8, 9].
5. **Signal Assessment and Prioritisation:** Associate verified buying signals with qualified accounts and determine their relative commercial priority[cite: 8].
6. **Audience Segmentation and Routing:** Classify accounts and route them through workflows according to ICP fit, signal evidence and qualification status[cite: 7, 8].
7. **Decision-Maker Enrichment:** Identify relevant economic buyers, finance stakeholders and other members of the buying committee[cite: 8].
8. **CRM Integration:** Import approved account records into HubSpot `Companies`, define `Moniepoint NG Revenue Pipeline` stages and run lifecycle MQL automation[cite: 7].
9. **Workflow Automation and Sheet Sync:** Connect Clay (`HTTP API` POST) to n8n (`Webhook` to `If` filter to `Google Sheets` append-or-update on `domain`) for qualified account syncing[cite: 5, 6].
10. **Sales Preparation and Human Review:** Produce structured prospect intelligence and enforce human review in `02 | Contacts` before outreach[cite: 8].

These capabilities describe the end-to-end architecture. Their current implementation status is tracked in the table below[cite: 5, 6, 7, 8].

## Repository Structure

| File / Directory    | Purpose                                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------- | --------------- |
| `CLAUDE.md`         | Project context and operating instructions                                                            |
| `icp/`              | Approved ICP definitions and buying-signal research                                                   |
| `icp/icp.md`        | Market and segment-level ICP research                                                                 |
| `icp/signals.md`    | Buying-signal research, evidence assessment and detection framework                                   |
| `research/`         | Structured research evidence and source registers                                                     |
| `research/icp/`     | ICP research source register and coverage data                                                        |
| `research/signals/` | Buying-signal research source register                                                                |
| `tools/`            | Python research and automation scripts                                                                |
| `architecture.md`   | Overall GTM systems architecture                                                                      |
| `workflow.md`       | Account qualification, signal detection, prioritisation and routing specification                     |
| `crm_lifecycle.md`  | HubSpot `Companies` import schema, lifecycle stage definitions, deal pipeline and active MQL workflow |
| `personas.md`       | Buying roles and decision-maker definitions                                                           |
| `.claude/skills/`   | Project-specific research and ICP evaluation skills                                                   |
| `work-log/`         | Chronological project activity records                                                                | [cite: 5, 7, 8] |

## Research and Automation

The Python research scripts automate parts of the market and buying-signal research process, while Clay, n8n and HubSpot handle workbook enrichment, qualified sheet sync and CRM lifecycle progression[cite: 5, 6, 7, 8].

### Market and ICP Research

The ICP research script uses:

- DuckDuckGo Search (`DDGS`) for public-source discovery[cite: 8].
- Trafilatura for webpage retrieval and text extraction[cite: 8].
- Gemini 3.1 Flash Lite for evidence-assisted research synthesis.
- JSON for structured source registration[cite: 8].
- Markdown for the resulting ICP research document[cite: 8].

It investigates multiple Nigerian business sectors rather than assuming the initial campaign segments are the only commercially viable opportunities[cite: 9].

The process records source URLs, research queries, retrieval timestamps, evidence types, extraction outcomes, research coverage and search failures.

### Buying-Signal Research

The buying-signal research script reads the approved `icp/icp.md` document as its authoritative campaign definition[cite: 10].

It investigates observable developments across all seven approved ICP segments and generates `icp/signals.md`[cite: 10].

Its research areas include:

- Finance, treasury and accounting recruitment.
- New branches, stations, depots and facilities.
- Business expansion and acquisitions.
- Supplier and distribution agreements.
- Payment infrastructure changes.
- Financial-management and reconciliation developments.
- Working-capital and operational changes[cite: 10].

The script preserves source evidence and distinguishes extracted webpage content from search-snippet-only evidence[cite: 10].

### Evidence Management

Both research processes maintain structured source registers to support traceability and subsequent validation[cite: 5].

Research outputs are saved as Markdown, while source metadata and evidence are retained in JSON[cite: 5, 8].

The research automation supports evidence discovery and synthesis. It does not independently establish that every generated finding is correct. Material claims and company-level signals require source validation[cite: 5, 8].

## Technology

- Python
- Gemini API
- Gemini 3.1 Flash Lite
- DuckDuckGo Search (`DDGS`)
- Trafilatura
- JSON
- Markdown
- Git and GitHub
- Clay
- Google Sheets
- n8n
- HubSpot[cite: 5, 6, 7, 8]

Python, Clay, Google Sheets, n8n and HubSpot are tracked against their current implementation status in the table below[cite: 5, 6, 7, 8].

## Current Implementation

The project currently includes:

- Automated public-source discovery across multiple Nigerian business sectors[cite: 8, 9].
- Webpage extraction and search-snippet fallback[cite: 10].
- Structured ICP research and source registration[cite: 5].
- Gemini-assisted market and buying-signal research synthesis[cite: 8, 10].
- Evidence coverage reporting and source provenance[cite: 8, 9].
- An approved seven-segment ICP structure[cite: 8, 9].
- A documented buying-signal research framework[cite: 10].
- A documented GTM systems architecture and account qualification/routing workflow[cite: 5, 8].
- A two-table Clay workbook (`01 | Accounts - Nigeria ICP` with 587 accounts and `02 | Contacts` with 294 contacts and `Ready to Contact?` QA gating)[cite: 8].
- A published n8n workflow (`Moniepoint NG - ICP Qualification & Sheets Sync`) routing qualified rows (`icp_status == "Qualified"` and non-empty `domain`) via `If` into Google Sheets (`Moniepoint NG - Qualified GTM Pipeline`) with domain matching, verified with `ABC Logistics` and populated with a 50-row batch[cite: 5, 6].
- A HubSpot `Companies` import of 66 `Primary` accounts, `Moniepoint NG Revenue Pipeline` stage definitions and the active `Moniepoint NG - Signal to Lifecycle MQL` workflow (62 enrolled into MQL; 4 excluded)[cite: 7].

Automated external outbound messaging is not active and requires explicit human approval[cite: 5, 8].

## Implementation Status

The project is being developed incrementally across the programme's weekly deliverables[cite: 8].

| Component                                        | Current Status                                                        |
| ------------------------------------------------ | --------------------------------------------------------------------- | ------------------ |
| GitHub repository and Context OS                 | Completed                                                             |
| ICP and market research automation               | Implemented                                                           |
| Buying-signal research automation                | Implemented                                                           |
| ICP, signals, architecture and workflow docs     | Documented                                                            |
| Account-level Clay enrichment (`01` & `02`)      | Implemented                                                           |
| Clay audience segmentation and routing workflow  | Implemented                                                           |
| HubSpot pipeline and lifecycle workflow          | Configured (66 accounts imported; MQL workflow active)                |
| n8n automation connected to Clay & Google Sheets | Published and tested (50-row batch synced; full re-run check pending) |
| Integrated GTM playbook and system demonstration | In progress                                                           | [cite: 5, 6, 7, 8] |

The Python research scripts automate public-source discovery, webpage extraction, evidence registration and Gemini-assisted research synthesis[cite: 8]. Clay, n8n, Google Sheets and HubSpot handle enrichment, qualification routing, qualified sheet syncing and CRM lifecycle configuration[cite: 5, 6, 7].

**The distinction is deliberate:** the architecture defines the complete intended system, while the implementation status records what has actually been built and validated[cite: 5, 8].

## System Design Principles

- **Evidence before assumptions:** Material company claims must be supported by traceable evidence[cite: 5, 8].
- **ICP before intent:** Establish account eligibility before using buying signals to prioritise it[cite: 5, 8].
- **Separate facts from inference:** Distinguish verified facts, reasonable inferences, hypotheses and unknown information[cite: 5, 8].
- **Preserve research provenance:** Retain source URLs, evidence types, retrieval information and research limitations[cite: 5, 8].
- **Validate company attribution:** Associate signals with the correct company, operating entity, subsidiary or parent organisation[cite: 5, 8].
- **Control false positives:** Account for stale vacancies, unverified expansion announcements, syndicated reporting and misleading signals[cite: 8, 10].
- **Do not confuse absence of evidence with negative evidence:** An undetected signal is not proof that a business lacks the underlying need[cite: 5, 8].
- **Human approval before engagement:** Research automation must not independently authorise external sales engagement[cite: 5, 8].
- **Separate proposed architecture from implemented functionality:** Documented future capabilities must not be presented as operational integrations[cite: 5, 8].

## Project Objective

Build a repeatable GTM intelligence system that turns public business information into structured account research, evidence-backed qualification, buying-signal assessment, audience segmentation, decision-maker intelligence and sales-ready prospect preparation[cite: 5, 8].

The intended outcome is a system that helps identify not simply which businesses resemble Moniepoint's target customers, but which qualified businesses have observable developments that make them more relevant to a commercial conversation[cite: 5, 8].

**Repository:** [GitHub: Moniepoint GTM Systems OS](https://github.com/Hinazom/moniepoint-gtm-systems-os)

## Visual Proof & System Evidence

All visual screenshots for the end-to-end GTM build (Clay audience segmentation, HubSpot revenue pipeline and lifecycle automation logs, and n8n webhook-to-Sheets execution runs) are available in the shared proof folder:

* **[View Visual Proof & Execution Logs (Google Drive)](https://drive.google.com/drive/folders/1AXeNhYSeQlbz9VcfCohxRxBtjWug9j3N?usp=sharing)**

## Case Study & Documentation
* **[Moniepoint GTM Systems OS: Evidence-Led Account Qualification & Routing (Notion)](https://app.notion.com/p/Moniepoint-GTM-Systems-OS-Evidence-Led-Account-Qualification-Routing-42d847c170ed80c3a30cccea4360f19c?source=copy_link)**
