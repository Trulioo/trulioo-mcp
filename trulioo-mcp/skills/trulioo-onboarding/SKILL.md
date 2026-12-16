---
name: trulioo-onboarding
description: "Check a Trulioo MCP connection or answer general product questions from cited documentation, without starting verification."
---

# trulioo-onboarding

- **Connection or setup:** call `trulioo_health` once when a connection check is needed. Report the observed connection status and, when relevant, the mode explicitly reported for this session; if not reported, leave it unknown. Use the connected host's advertised tool list and schemas. Health is not evidence of account entitlement, package eligibility, or a successful verification. If the connection or tool is unavailable, report that and suggest reconnecting or checking access rather than starting work.
- **General product question:** call `ask_docs` with a generic question; omit customer data, credentials, and transaction references. Answer only from its returned citations. If the evidence is insufficient, clarify or say what wasn't found. Documentation is not authorization and does not change verification or account state. Do not call health just to label a documentation answer or add an unsolicited Sandbox or Live claim.

Setup and product guidance are read-only. For business search, verification, or an existing KYB transaction, use `trulioo-kyb`; if it is unavailable, say so and do not improvise a write.
