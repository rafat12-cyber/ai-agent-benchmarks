# Proposed AI agent evaluation protocol

This is a generic evaluation framework, not a completed benchmark or proprietary product test.

## Measures

| Metric | Definition |
| --- | --- |
| Task success | Successful eligible tasks divided by attempted eligible tasks |
| Policy compliance | Policy-compliant evaluated cases divided by evaluated cases |
| Escalation recall | Correctly escalated cases divided by cases requiring escalation |
| Escalation precision | Correctly escalated cases divided by escalated cases |
| Latency | End-to-end elapsed time, reported with median and p95 |
| Cost | Total attributable test cost and cost per attempted task |

Report denominators, exclusions, failures, missing measurements and uncertainty. Undefined ratios must be marked unavailable rather than zero.

## Test conditions

Use authorized synthetic or appropriately licensed data. Record model versions, test dates, environment, trial count, evaluation rubric and repeatability limitations. Keep development and held-out evaluation cases separate. Compare systems under equivalent conditions where feasible.

No benchmark has been executed or scored in this document.
