---
description: Route a business search, verification, or retained KYB result request to the Trulioo KYB skill.
argument-hint: "[business_name] [country_code]"
---

Use `$ARGUMENTS` as request context, not as authorization for a write. Follow `trulioo-kyb` for business work or `trulioo-onboarding` for connection and general product questions. If the required skill cannot be loaded, tell the user and stop; never improvise a write.
