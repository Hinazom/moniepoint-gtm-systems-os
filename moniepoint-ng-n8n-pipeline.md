# Moniepoint NG — Clay to n8n Qualification & Sheets Pipeline

## Architecture & Stack

- **Source & Enrichment:** Clay (`01 | Accounts - Nigeria ICP`, manual run mode) using an `HTTP API` `POST` column sending JSON payloads with `company_name`, `domain`, `segment`, `outlet_count`, `icp_status`, `signal_combination`, `target_buying_roles`, and `commercial_buying_angle`.
- **Orchestration & Routing:** n8n (`Moniepoint NG - Clay to Google Sheets GTM Sync`, published production webhook) with an `If` node filtering on `icp_status == "Qualified"` AND `domain` not empty.
- **System of Record & Audit Logging:** Google Sheets (`Moniepoint NG - n8n automated Qualified GTM Pipeline`) with:
  - **Qualified / Primary Tab:** Configured with **Append or update row in sheet**, matching on `domain` across columns `company_name`, `domain`, `clean_icp_segment`, `clean_icp_status`, `rejection_reason`, and `timestamp` (alongside existing pipeline columns).
  - **Audit / Rejection Tab (`Needs Review`):** Wired from the `If` node's `false` branch using **Append Row** (`Log Rejected Lead (Audit)`) to capture rejected or incomplete records chronologically with `company_name`, `domain`, `clean_icp_segment`, `clean_icp_status`, `rejection_reason`, and `timestamp`.

## Qualification & Routing Logic

- **Qualified (`true` branch):** Routes `Qualified` accounts with a non-empty `domain` into the primary Google Sheets upsert flow so high-fit Nigerian accounts (such as logistics/haulage and multi-outlet operators) are tracked with tailored Moniepoint POS and expense-card buying angles.
- **Rejected / Audit (`false` branch):** Captures records that fail qualification or lack a domain in the `Needs Review` tab instead of dropping them silently, dynamically evaluating `rejection_reason` (`Missing Domain` vs. `Unqualified ICP Status (...)`) and recording an ISO timestamp via `{{ $now.toISO() }}`.

## Data Reliability, Debugging & Idempotency

- **Quoted JSON Mapping:** Used quoted field mapping in Clay to prevent JSON parsing errors on multi-word segments, role titles, and buying angles.
- **Test-to-Production Webhook Cutover & Republishing:** Verified changes on the n8n Test URL before publishing updated workflow versions to the live Production URL so production executions reflect the latest editor changes rather than older published versions (`V3 -audit-branch-retry`).
- **Explicit Match-Key Mapping in n8n:** Resolved the `The 'Column to Match On' parameter is required` error on the primary upsert node by mapping `{{ $json.body.domain }}` into the `domain (using to match)` field under **Values to Send**, rather than only selecting `domain` in the dropdown.
- **Clean `Append Row` Audit Node Configuration:** Resolved the `'columns.matchingColumns' is required for the Append or Update Row operation` error on the rejected-lead branch by creating a dedicated **Append Row** node (`append: sheet`) rather than switching an `appendOrUpdate` node in place where stale `matchingColumns` state persisted.
- **Retry Guardrails on Sheet Writes:** Enabled **Retry On Fail** (3 tries, 2000ms interval) in node settings to handle transient Google Sheets API or rate-limit hiccups.
- **Idempotent Upserts on `domain`:** Used **Append or update row in sheet** matched on `domain` on the qualified path so re-running rows updates existing records instead of creating duplicates.
- **Controlled Batch Execution in Clay:** Handled Clay's manual run mode and preset run prompts (first 10 rows / out-of-date rows) to run targeted account batches cleanly.

## Verified Sample & Batch Status

- Verified end-to-end execution with `ABC Logistics` (`abccargoxpress.com`, `Logistics & Haulage`, `58` outlets, `Qualified`, `EXPANSION_ONLY`) writing cleanly to Row 2 of the qualified pipeline sheet.
- Populated a 50-row batch into the destination Google Sheet (confirm re-run idempotency on 1–2 rows if you haven't tested re-runs post-batch yet).
- Verified the `If` `false` branch routing and `Needs Review` audit logging behavior in n8n.

## Next Steps & Roadmap

- **Immediate Hygiene & Export:** Confirm all fields on `Log Rejected Lead (Audit)` are cleanly mapped (`clean_icp_status` pointing to `.icp_status`, `rejection_reason`, and `timestamp`), publish the latest workflow version to Production, re-test a rejected Clay row against the Production URL, and export the sanitized workflow `.json` to GitHub.
- **High-Priority Alerting:** Add a high-priority alert branch (Slack or email) for large-footprint accounts (e.g., 50+ outlets).
- **CRM & Outbound Sync:** Sync qualified records into a CRM or outbound sequencer once sheet data hygiene is verified.
