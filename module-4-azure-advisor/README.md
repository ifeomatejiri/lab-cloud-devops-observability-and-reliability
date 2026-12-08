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
| Recommendation | `Consider purchasing a savings plan to unlock lower prices` |
| Category | `cost` |
| Affected resource | `Azure subscription 1` |
| Potential benefit | `Estimated 457 USD yearly savings (High  impact)on eligible compute usage` |
| Risk or dependency | `Financial commitment risk if the lab environment is temporary or changes` |
| Decision | `reject` |
| Reason | `This is a short-term lab environment rather than a steady production workload, so committing to a savings plan is not appropriate.` |
| Validation plan | `Monitor spend in Cost Management and reconsider only if a long-term production workload is approved.` |

## Questions to ask before acting

- Is the resource genuinely underused across the relevant business cycle?
This is a short-term lab, not steady production. Long-term usage history is limited.
- Is it needed for resilience, recovery, or scheduled work?
A saving plan is only a billing commitment. It does not affect lab resilience or scheduled tasks.
- What is the expected saving or performance benefit?
Azure Advisor estimates up to 457 USD yearly savings (High impact). Performance stays the same.
- Could the change cause downtime or reduce capacity?
No downtime or capacity reduction.
- Is there an approval, maintenance window, backup, or rollback plan?
Not approved for a temporary lab. A savings plan locks in spend and is not easily reversible.
- How will the result be measured?
Decision is reject. Track spend in Cost Management. Revisit only if a long-term production workload is approved.

## Completion checklist

- [x] I opened Azure Advisor.
- [x] I reviewed recommendations in the available categories.
- [x] I documented at least one recommendation, if one was available.
- [x] I explained why the recommendation is not an automatic order.
- [x] I did not make an unapproved resource change.

## Key takeaway

Azure Advisor helps identify opportunities. A responsible engineer validates the context, assesses risk, gets approval where needed, and measures the outcome.
