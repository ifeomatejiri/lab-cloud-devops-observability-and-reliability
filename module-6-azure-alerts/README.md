# Module 6: Azure Monitor Alerts

## Objective

Create an alert that responds to meaningful user impact rather than every small change in an infrastructure metric.

## What is an alert?

An alert evaluates monitoring data against a condition. When the condition is met, Azure can create an alert instance and trigger an action, such as sending a notification through an action group.

An alert rule generally includes:
- The resource or scope being monitored.
- The signal or data source.
- A condition and threshold.
- An evaluation frequency and lookback period.
- Severity and alert details.
- An action group, if notifications or automated actions are required.

## Alert on user impact

A CPU spike does not always mean users are affected. A more useful alert often measures an application symptom, such as:

- A high percentage of failed requests.
- A sustained increase in request duration.
- A failed availability test.
- A service-level indicator approaching or breaching its SLO.

Infrastructure alerts are still useful, but should be chosen based on operational risk and workload context.

## Example alert design

**Scenario:** A checkout application has a 99.9% successful-request SLO.

Possible alert design:
- Signal: failed request percentage from application telemetry.
- Condition: failure percentage exceeds an agreed threshold.
- Duration: condition persists across multiple evaluations to reduce noise.
- Scope: the production checkout application.
- Severity: selected according to business impact and response urgency.
- Action: notify the on-call team through an approved action group.

The exact threshold and duration must be chosen using the application's baseline, traffic volume, SLO, and incident response policy. Do not copy a sample threshold into production without validating it.

## Practical exercise: plan an alert

Before creating a rule, answer:

1. What user journey or service matters?
Blob storage read/write availability for `stobservabilityifeoma26` in `rg-observability-lab`.
2. What telemetry measures its success or failure?
Azure storage platform metric `Availability` (%).
3. What level of impact requires action?
average availability dropping below `99.5% (Sev 2 - warning), indicating degraded storage reachability before a total outage.
4. How long should the condition persist before notifying someone?
Evaluated every `5 minutes`over a `15-minutes` aggregation window to filter out brief transient blips. 
5. Who should receive the notification?
`None` configured for this lab environment(in production,this cloud operations on-call action group). 
6. How will the alert be tested safely?
Verified rule evaluation logic and portal configuration (`alert-storage-availability-low-ifeoma`) without injecting disruptive load, then disabled the rule after capturing verification evidence.

## Azure portal workflow

The precise screens depend on the signal type and resource:

1. Open **Azure Monitor** in the Azure portal.
2. Open **Alerts** and choose to create an alert rule.
3. Select the resource scope.
4. Choose a supported signal, such as an Application Insights metric or an Azure Monitor metric.
5. Configure the condition, aggregation, evaluation period, and threshold.
6. Set the severity and alert rule name.
7. Attach an action group if a notification is required and you are authorised to use it.
8. Review the rule and create it.
9. Validate it using a safe test or observed telemetry. Avoid generating disruptive load or deliberately breaking production.

## Reducing alert noise

- Alert on symptoms users care about, not every minor metric movement.
- Use an appropriate evaluation window to avoid reacting to brief spikes.
- Set thresholds using historical behaviour and SLOs.
- Avoid duplicate alerts for the same underlying incident.
- Include clear descriptions and response guidance.
- Review alerts regularly and retire rules that do not lead to useful actions

## Alert documentation template

| Field | Your configuration |
|---|---|
| Alert name | `alert-storage-availability-low-ifeoma` |
| Resource scope | `stobservabilityifeoma26` (Storage account in `rg-observability-lab`) |
| Signal | `Availability` (Platform metric) |
| Condition | `Average Availability < 99.5%` |
| Evaluation frequency | `Every 5 minutes` (15-minute lookback window) |
| Severity | `Sev 2 (Warning)` |
| Action group | `None` (lab environment; alert rule disabled after verification to avoid noise) |
| Test result | Alert rule created, verified in Azure Monitor (`Sev 2 - Warning`, `Availability < 99.5%`), and documented (`07-Storage-Availability-Alert.png`) |

![Storage Availability Alert Rule](../screenshots/07-Storage-Availability-Alert.png)

## Completion checklist                        

- [x] I identified a user-impacting signal.
- [x] I selected a suitable resource scope.
- [x] I configured and reviewed an alert condition.
- [x] I configured an action group if required and verified the rule in Azure Monitor

## Key takeaway

A good alert is actionable. It tells the right person about a meaningful problem while avoiding unnecessary notifications.
