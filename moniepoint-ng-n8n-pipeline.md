# Moniepoint NG — Clay to n8n Qualification & Sheets Pipeline

## Architecture & Stack

- **Source & Enrichment:** Clay (`01 | Accounts - Nigeria ICP`, manual run mode) using an `HTTP API` `POST` column sending JSON payloads with `company_name`, `domain`, `segment`, `outlet_count`, `icp_status`, `signal_combination`, `target_buying_roles`, and `commercial_buying_angle`.
- **Orchestration & Routing:** n8n (`Moniepoint NG - ICP Qualification & Sheets Sync`, published production webhook) with an `If` node filtering on `icp_status == "Qualified"` AND `domain` not empty.
- **System of Record:** Google Sheets (`Moniepoint NG - Qualified GTM Pipeline`) configured with **Append or update row in sheet**, matching on `domain` across columns `company_name`, `domain`, `clean_icp_segment`, `clean_outlet_count`, `clean_icp_status`, `buying_signal`, `target_buying_roles`, and `commercial_buying_angle`.

## Qualification & Routing Logic

- Filters out unqualified and incomplete records at the `If` node so only `Qualified` accounts with a non-empty `domain` enter the `true` branch.
- Keeps the downstream sheet focused on high-fit Nigerian accounts (such as logistics/haulage and multi-outlet operators) with tailored Moniepoint POS and expense-card buying angles.

## Data Reliability, Debugging & Idempotency

- **Quoted JSON Mapping:** Used quoted field mapping in Clay to prevent JSON parsing errors on multi-word segments, role titles, and buying angles.
- **Test-to-Production Webhook Cutover:** Moved from test webhook URLs to the published production webhook and republished workflow versions (`v2 - ICP Filter & Google Sheets Sync`) after adding the `If` and `Google Sheets` nodes.
- **Explicit Match-Key Mapping in n8n:** Resolved the `The 'Column to Match On' parameter is required` error by mapping `{{ $json.body.domain }}` into the `domain (using to match)` field under **Values to Send**, not just selecting `domain` in the dropdown.
- **Idempotent Upserts on `domain`:** Used **Append or update row in sheet** matched on `domain` so re-running rows updates existing records instead of creating duplicates.
- **Controlled Batch Execution in Clay:** Handled Clay's manual run mode and preset run prompts (first 10 rows / out-of-date rows) to run targeted account batches cleanly.

## Verified Sample & Batch Status

- Verified end-to-end execution with `ABC Logistics` (`abccargoxpress.com`, `Logistics & Haulage`, `58` outlets, `Qualified`, `EXPANSION_ONLY`) writing cleanly to Row 2 of `Moniepoint NG - Qualified GTM Pipeline`.
- Populated a 50-row batch into the destination Google Sheet (confirm re-run idempotency on 1–2 rows if you haven't tested re-runs post-batch yet).

## v3 Roadmap

- Add a high-priority alert branch (Slack or email) for large-footprint accounts (e.g., 50+ outlets).
- Sync qualified records into a CRM or outbound sequencer once sheet data hygiene is verified.
