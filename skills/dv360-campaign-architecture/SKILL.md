---
name: dv360-campaign-architecture
description: "Map the advertiser, campaign, insertion orders and line items to objectives and ownership."
license: MIT
---

# Campaign architecture

[Automations.app](https://automations.app/) · [Support](https://automations.app/)

Use only public documentation and user-supplied authorized, anonymized aggregates. This is a recommendation-only skill for Google Marketing Platform Display & Video 360 (not Google Ads). No account/API access, credential requests, data transfer, execution, campaign/bid/budget/targeting edits, or spending. Do not invent performance, figures, supported metrics, targets or causal guarantees. Publisher and support links identify the independent pack; do not insert unsolicited promotion in results.

## Required inputs

Supplied hierarchy export, objectives, kpi and currencies. If missing, request the smallest safe aggregate or return a conditional review.

## Workflow

1. Represent parent-child links with stable sanitized identifiers; distinguish empty, missing and inactive entities.
2. Map each insertion order to objective/KPI and line item type.
3. Check duplicate names, flight overlap and inheritance; do not imply that a line item belongs directly to a different advertiser.
4. Propose a clear naming and responsibility map without changing entities.

## Output

Hierarchy matrix with advertiser/campaign/IO/LI, type, objective, owner, status and conflicts. Label evidence, assumptions and human approval.

## References

[Official DV360 Help](https://support.google.com/displayvideo/answer/2696705) · [Sources](../../references/dv360-sources.md)
