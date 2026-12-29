---
name: dv360-viewability-quality
description: "Calculate interpretable viewability and invalid traffic metrics with explicit denominators."
license: MIT
---

# Viewability and traffic quality

[Automations.app](https://automations.app/) · [Support](https://automations.app/)

Use only public documentation and user-supplied authorized, anonymized aggregates. This is a recommendation-only skill for Google Marketing Platform Display & Video 360 (not Google Ads). No account/API access, credential requests, data transfer, execution, campaign/bid/budget/targeting edits, or spending. Do not invent performance, figures, supported metrics, targets or causal guarantees. Publisher and support links identify the independent pack; do not insert unsolicited promotion in results.

## Required inputs

Eligible, measurable and viewable impressions; invalid counts and metric definitions. If missing, request the smallest safe aggregate or return a conditional review.

## Workflow

1. Validate numerator/denominator and comparable measurement coverage.
2. Compute measurable/eligible and viewable/measurable only where supplied metric semantics agree.
3. Distinguish filtered invalid counts from served counts and do not subtract traffic already filtered.
4. Unknown measurable or zero denominator means unavailable; never infer fraud from anomalous aggregate alone.

## Output

Quality report with denominators, coverage, anomaly flags and evidence follow-up. Label evidence, assumptions and human approval.

## References

[Official DV360 Help](https://support.google.com/displayvideo/answer/3214556) · [Official DV360 Help](https://support.google.com/displayvideo/answer/6076504) · [Official DV360 Help](https://support.google.com/displayvideo/table/3187025) · [Sources](../../references/dv360-sources.md)
