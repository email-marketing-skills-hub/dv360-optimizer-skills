---
name: dv360-audience-targeting
description: "Audit supplied aggregate audience and targeting settings, and flag consent risks."
license: MIT
---

# Audience and targeting review

[Automations.app](https://automations.app/) · [Support](https://automations.app/)

Use only public documentation and user-supplied authorized, anonymized aggregates. This is a recommendation-only skill for Google Marketing Platform Display & Video 360 (not Google Ads). No account/API access, credential requests, data transfer, execution, campaign/bid/budget/targeting edits, or spending. Do not invent performance, figures, supported metrics, targets or causal guarantees. Publisher and support links identify the independent pack; do not insert unsolicited promotion in results.

## Required inputs

Targeting summary, geography, audience source/authorization and objective. If missing, request the smallest safe aggregate or return a conditional review.

## Workflow

1. Trace advertiser, IO and LI targeting and identify interaction of inclusion/exclusion constraints.
2. Treat unknown and suppressed segment metrics as missing, not zero.
3. Do not request or infer personal identifiers, sensitive characteristics or eligibility, or propose policy evasion.
4. Check consent and permissible audience use; propose contextual alternatives as appropriate.

## Output

Targeting constraint matrix and privacy-compliant decision memo. Label evidence, assumptions and human approval.

## References

[Official DV360 Help](https://support.google.com/displayvideo/answer/2948712) · [Official DV360 Help](https://support.google.com/displayvideo/answer/2949929) · [Sources](../../references/dv360-sources.md)
