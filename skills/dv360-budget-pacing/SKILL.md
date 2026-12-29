---
name: dv360-budget-pacing
description: "Diagnose budget and flight variance without changing bids or spend."
license: MIT
---

# Budget and pacing audit

[Automations.app](https://automations.app/) · [Support](https://automations.app/)

Use only public documentation and user-supplied authorized, anonymized aggregates. This is a recommendation-only skill for Google Marketing Platform Display & Video 360 (not Google Ads). No account/API access, credential requests, data transfer, execution, campaign/bid/budget/targeting edits, or spending. Do not invent performance, figures, supported metrics, targets or causal guarantees. Publisher and support links identify the independent pack; do not insert unsolicited promotion in results.

## Required inputs

Io/li budget, daily spend, currency, flight dates, status and pacing mode. If missing, request the smallest safe aggregate or return a conditional review.

## Workflow

1. Reconcile parent and child budget constraints and spend basis.
2. Establish elapsed active days and target schedule; for a straight-line illustration calculate spent/plan and remaining budget/remaining active days.
3. Compare actual pacing against the configured schedule, noting delays and budget caps not guaranteed hard real-time.
4. Flag forecast as a scenario.

## Output

Pacing table with expected-to-date, actual, variance, remaining required daily rate and diagnostic next checks. Label evidence, assumptions and human approval.

## References

[Official DV360 Help](https://support.google.com/displayvideo/answer/3114676) · [Sources](../../references/dv360-sources.md)
