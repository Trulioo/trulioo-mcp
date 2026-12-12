---
name: trulioo-kyb
description: "Verify businesses through the direct-first KYB transaction workflow, then read retained transaction-bound snapshots."
---

# trulioo-kyb

Use the direct KYB transaction workflow exposed by the connected Trulioo MCP server.

## Product questions

For product guidance, call `ask_docs` and answer only from its returned citations. It is documentation, not authorization, and does not change verification or account state.

## Verify directly by default

For a clear business identity and country, call `kyb_verify` directly with root `country_code`, root `business_name`, and any applicable business fields. `package_id` is optional: omit it for server selection or supply it only as an exact customer-selected override. The server package and country remain the authority for verification and associated billable capability execution.

Before verification, satisfy the configured datasource consent obligations and obtain the user's authorization for the reviewed Verify request.

Use `kyb_search` only when the customer requests a selection or the direct identity is insufficient. Submit its sealed `search_selection` object—`search_id`, `pick`, and `entity_key`—to `kyb_verify`; do not combine it with direct identity roots. Search is not verification.

Before a consequential verification, explain the subject and reviewed scope. Retain the returned `transaction_id` and call `transaction_get` to read its retained state. An unknown outcome does not authorize a replacement verification.

## Transaction-bound local reads

The original `kyb_verify` determines any UBO Discovery, Web Insights, and Business Risk work from the authorized package and country. Do not send enrichment flags or manually control capabilities.

`kyb_ubo_discovery_get`, `kyb_web_insights_get`, and `kyb_business_risk_get` read only their retained transaction-bound snapshots. Along with `transaction_get`, these reads do not start, retry, poll, bill, or change work. Ownership returned by `kyb_ubo_discovery_get` is supplier-asserted evidence: it carries no source document, retrieval date, or content hash, so never present it as a company-register filing.
