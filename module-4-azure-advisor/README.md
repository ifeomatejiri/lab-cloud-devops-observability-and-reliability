# Module 4: Azure Advisor and Resource Optimisation

## Objective

Use Azure Advisor recommendations to identify possible cost and performance improvements, then evaluate each recommendation before taking action.

## What is Azure Advisor?

Azure Advisor analyses configuration and usage signals from Azure resources and provides recommendations across several areas:

- Cost
- Security
- Reliability
- Operational excellence
- Performance

Recommendations are guidance, not automatic instructions. The engineer must consider the workload, business requirements, availability needs, and risk before implementing a change.

## Examples of recommendations

- A virtual machine may be oversized for its observed workload.
- A resource may be underused and could be resized or stopped on an agreed schedule.
- A service may have a reliability configuration worth reviewing.
- A resource may have a security recommendation that needs investigation.

An apparently idle resource may still be required for disaster recovery, month-end processing, standby capacity, or an upcoming workload.

## Practical exercise

1. Open the Azure portal.
2. Search for **Advisor**.
3. Review the recommendation overview.
4. Open each relevant category.
5. Select a recommendation and inspect its details, affected resource, estimated impact, and suggested action.
6. Record whether you would implement, defer, or reject the recommendation, and explain why.
7. Do not resize, stop, delete, or otherwise change a resource without permission and an impact assessment.

## Recommendation review template

| Field | Your finding |
|---|---|
| Recommendation | `<title>` |
| Category | `<cost, security, reliability, performance, or operational excellence>` |
| Affected resource | `<resource>` |
| Potential benefit | `<what may improve>` |
| Risk or dependency | `<what could be affected>` |
| Decision | `<implement, defer, or reject>` |
| Reason | `<explanation>` |
| Validation plan | `<how you would confirm the change worked>` |

## Questions to ask before acting

- Is the resource genuinely underused across the relevant business cycle?
- Is it needed for resilience, recovery, or scheduled work?
- What is the expected saving or performance benefit?
- Could the change cause downtime or reduce capacity?
- Is there an approval, maintenance window, backup, or rollback plan?
- How will the result be measured?

## Completion checklist

- [ ] I opened Azure Advisor.
- [ ] I reviewed recommendations in the available categories.
- [ ] I documented at least one recommendation, if one was available.
- [ ] I explained why the recommendation is not an automatic order.
- [ ] I did not make an unapproved resource change.

## Key takeaway

Azure Advisor helps identify opportunities. A responsible engineer validates the context, assesses risk, gets approval where needed, and measures the outcome.
