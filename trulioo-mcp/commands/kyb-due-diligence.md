---
description: Verify a business directly by default or use an explicitly requested search selection, then read transaction-bound KYB lifecycle and specialty snapshots.
argument-hint: "[business_name] [country_code]"
---

For product guidance, call `ask_docs` and use only its returned citations. It is documentation, not authorization, and does not change verification or account state.

Use `$ARGUMENTS` as supplied context and follow `trulioo-onboarding` and `trulioo-kyb`. For a clear business and country, review then call direct `kyb_verify` with root `country_code`, root `business_name`, optional BRN/`business_data_fields`, and only outer exact optional `package_id`. Do not require Search.

Before verification, satisfy the configured datasource consent obligations and obtain the user's authorization for the reviewed Verify request.

Search only when selection is requested or direct identity is insufficient. For a requested selection, call `kyb_search` once, then call `kyb_verify` once with only `search_selection`. It is authoritative and has only `search_id`, `pick`, and `entity_key`; do not combine it with direct roots. Submit either direct identity or the search selection, never both.

During the original `kyb_verify`, the selected package and country derive enabled UBO Discovery, Web Insights, and Business Risk enrichments internally. The outer exact optional `package_id` only selects an eligible Verify package; do not send enrichment flags or manually control capabilities.

Use `transaction_get(transaction_id)` for its compact, effect-free lifecycle view. For ownership, use only `kyb_ubo_discovery_get(transaction_id)` on the original Verify transaction. It is a transaction-bound local read that never calls a provider, polls, bills, retries, or changes state. Its result is a persisted ownership snapshot, not a flat ownership-graph field. Treat the ownership snapshot as supplier ownership evidence, not source-document evidence: it has no source document, retrieval date, or content hash for the ownership relationships. It does not prove execution, completeness, or register coverage. Use `kyb_web_insights_get(transaction_id)` or `kyb_business_risk_get(transaction_id)` only to read the corresponding package-derived snapshot for that same transaction. No request starts work after Verify.
