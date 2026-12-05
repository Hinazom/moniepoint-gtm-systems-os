# Lifecycle & Pipeline Architecture — Moniepoint NG

## 1. Account Ingestion & Routing Schema

- **Source Table:** Clay `01 | Accounts` (`Primary` segment — 66 high-priority Moniepoint NG accounts).
- **CRM Destination:** HubSpot `Companies` object (imported via Advanced Import after stripping intermediate JSON/Clay metadata columns).
- **Mapped Properties:**
  - `Inputs` → `Company name`
  - `Domain` → `Company domain name`
  - `LinkedIn URL` → `LinkedIn URL`
  - `Account Tier Router` → `GTM Routing Tier` (Dropdown)
  - `Annual Revenue Range` → `Annual Revenue Range`
  - `Employee Count` → `Employee Count Enriched`

---

## 2. Lifecycle Stage Definitions & Entry Criteria

| Lifecycle Stage                    | Entry Criteria                                                                                                   | Operational Meaning                                                                                                |
| :--------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Lead / Unqualified (Default)**   | Accounts routed as `Otherwise` or missing a verified `Company domain name`.                                      | Held out of MQL automation pending domain enrichment or manual data review.                                        |
| **Marketing Qualified Lead (MQL)** | `Company domain name` is known **AND** `GTM Routing Tier` is `Rule 1` or `Signal combination is expansion only`. | Account exhibits verified ICP fit and active buying signals; ready for contact enrichment and outbound sequencing. |
| **Sales Qualified Lead (SQL)**     | MQL account with enriched decision-maker contacts attached (`02                                                  | Contacts`) and confirmed commercial engagement/fit.                                                                | Validated buying intent with an identified stakeholder; ready for discovery call booking. |
| **Opportunity**                    | Active deal created and advancing in the **Moniepoint NG Revenue Pipeline**.                                     | Qualified commercial opportunity with scoped payment/banking volume and active deal progression.                   |
| **Customer**                       | Deal marked `Closed Won` in the **Moniepoint NG Revenue Pipeline**.                                              | Live merchant/enterprise account onboarded onto Moniepoint Business Banking & Payments.                            |

---

## 3. Deal Pipeline Stage Definitions (`Moniepoint NG Revenue Pipeline`)

1. **Discovery & Fit Validated:** Initial qualification completed with finance, operations, or executive decision-maker; current payment/POS/treasury pain points confirmed.
2. **Proposal / Commercial Scope:** Transaction volume, settlement requirements, and pricing/API scope defined and shared.
3. **Negotiation & Compliance (KYC/KYB):** Commercial terms under review alongside Nigerian regulatory/KYB documentation.
4. **Closed Won:** Contract signed and account handed off to onboarding/implementation.
5. **Closed Lost:** Deal disqualified, stalled, or lost to competitor (log loss reason).

---

## 4. Active HubSpot Automation (`Moniepoint NG - Signal to Lifecycle MQL`)

- **Object Type:** Company-based workflow
- **Status:** Active (`ON`)
- **Enrollment Trigger (`AND` logic):**
  - `Company domain name` **is known** _(excludes incomplete/domain-less records)_
  - `GTM Routing Tier` **is any of** `Signal combination is expansion only` OR `Rule 1`
- **Action:** `Edit record` → Set `Lifecycle stage` = `Marketing Qualified Lead`
- **Re-enrollment:** Off
- **Initial Batch Metrics:**
  - **Total Imported Accounts:** 66
  - **Enrolled into MQL:** 62 (59 `Signal combination is expansion only` + 3 `Rule 1`)
  - **Excluded:** 4 (`Otherwise` tier, including 2 records missing domains: _Sunrise Pharmacy and Supermarket_ and _Nepal Fill Station_)



  ## 1.1 Custom Properties & Import Hygiene
- **Pre-Import Prep:** Stripped intermediate JSON synthesis and Clay metadata columns; verified `Company domain name` formatting to support deduplication/matching.
- **Custom & Standard Properties:** Configured dropdown options for `GTM Routing Tier` (`Rule 1`, `Signal combination is expansion only`, `Otherwise`) alongside `Annual Revenue Range` and `Employee Count Enriched`.

## 2.1 Contact Ingestion & Company Association (`02 | Contacts`)
- **Contact Scope:** Decision-maker and stakeholder contacts from `02 | Contacts` associated to parent `Companies` records in HubSpot.
- **Matching & Hygiene:** Deduplicated on contact identifier (such as email) and linked to the corresponding `Company` record so SQL qualification reflects stakeholder coverage on an MQL account.

## 3.1 Deal Creation & Stage Governance
- **Deal Association:** Deals in `Moniepoint NG Revenue Pipeline` link to their parent `Company` and key buying-committee `Contacts`.
- **Stage Exit/Entry Notes:** Document commercial scope and Nigerian KYC/KYB readiness prior to advancing into later stages, and record structured loss reasons on `Closed Lost`.
