---
name: dv360-performance-report
description: "Construct a compatible report plan and recalculate weighted KPIs from approved aggregate exports."
license: MIT
---

# Report specification and KPI synthesis

[Automations.app](https://automations.app/) · [Support](https://automations.app/)

Use only public documentation and user-supplied authorized, anonymized aggregates. This is a recommendation-only skill for Google Marketing Platform Display & Video 360 (not Google Ads). No account/API access, credential requests, data transfer, execution, campaign/bid/budget/targeting edits, or spending. Do not invent performance, figures, supported metrics, targets or causal guarantees. Publisher and support links identify the independent pack; do not insert unsolicited promotion in results.

## Required inputs

Report scope, grain, date/time zone, currency, attribution and cost basis. If missing, request the smallest safe aggregate or return a conditional review.

## Workflow

1. Define dimension grain and filters, validate missing versus true zero and duplicate subtotal rows.
2. Use CTR clicks/impressions, eCPM cost/impressions*1000, CPC cost/clicks and CPA cost/conversions; if ROAS uses revenue, match cost basis and currency.
3. Aggregate numerators and denominators, never average ratios.
4. Use null for division by zero.

## Output

Report request specification and reconciled KPI table with assumptions and missing-field list. Label evidence, assumptions and human approval.

## References

[Official DV360 Help](https://support.google.com/displayvideo/answer/7674615) · [Official DV360 Help](https://support.google.com/displayvideo/table/3187025) · [Sources](../../references/dv360-sources.md)
