---
name: dv360-floodlight-measurement
description: "Reconcile conversion definitions and attribution differences using supplied aggregate evidence."
license: MIT
---

# Floodlight measurement QA

[Automations.app](https://automations.app/) · [Support](https://automations.app/)

Use only public documentation and user-supplied authorized, anonymized aggregates. This is a recommendation-only skill for Google Marketing Platform Display & Video 360 (not Google Ads). No account/API access, credential requests, data transfer, execution, campaign/bid/budget/targeting edits, or spending. Do not invent performance, figures, supported metrics, targets or causal guarantees. Publisher and support links identify the independent pack; do not insert unsolicited promotion in results.

## Required inputs

Floodlight activity names, windows, attribution model, count method, aggregate conversions/revenue. If missing, request the smallest safe aggregate or return a conditional review.

## Workflow

1. Map activity to business event and include click/view definitions; note counting method, attribution and lag.
2. Distinguish DV360 from Google Ads and CM360 totals; shared tracking does not license adding platform conversions.
3. Examine gaps from redacted aggregate counts only; do not handle tags, IDs or personal records.

## Output

Conversion definition matrix, discrepancies and test plan for owner. Label evidence, assumptions and human approval.

## References

[Official DV360 Help](https://support.google.com/displayvideo/answer/2823400) · [Official DV360 Help](https://support.google.com/displayvideo/answer/3027419) · [Sources](../../references/dv360-sources.md)
