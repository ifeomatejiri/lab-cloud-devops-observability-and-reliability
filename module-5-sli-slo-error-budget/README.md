# Module 5: SLI, SLO, and Error Budgets

## Objective

Define a Service Level Indicator (SLI), a Service Level Objective (SLO), and calculate an error budget for an availability target and time window.

## SLI: Service Level Indicator

An SLI is a measurable indicator of the service a user experiences.

Examples:
- Successful request percentage.
- Availability percentage.
- Request latency, such as the percentage of requests completed within 500 milliseconds.

An SLI needs a clear measurement method, eligible events, and a time window.

## SLO: Service Level Objective

An SLO is the target value for an SLI over a defined period.

Example:

"Our checkout service will successfully process at least 99.9% of eligible requests in each rolling 30-day period."

This statement identifies the indicator, target, service, and time window.

## Error budget

The error budget is the amount of unreliability permitted by the SLO.

For an availability SLO:

**Error budget percentage = 100% - SLO target**

**Error budget time = total time in the window × (1 - SLO target as a decimal)**

### Worked example: 99.9% availability over 30 days

1. SLO target = 99.9%.
2. Allowed unavailability = 100% - 99.9% = 0.1%.
3. Thirty days = 30 × 24 × 60 = 43,200 minutes.
4. Error budget = 43,200 × 0.001 = **43.2 minutes**.

At a 99.9% availability target over 30 days, the theoretical error budget is 43.2 minutes of unavailability.

### More examples

| SLO | Window | Allowed unavailability | Error budget |
|---|---:|---:|---:|
| 99% | 30 days | 1% | 7 hours 12 minutes |
| 99.9% | 30 days | 0.1% | 43.2 minutes |
| 99.95% | 30 days | 0.05% | 21.6 minutes |
| 99.99% | 30 days | 0.01% | 4.32 minutes |

These calculations assume a 30-day window of 43,200 minutes and a simple time-based availability measure. A request-based SLI uses eligible request counts instead of elapsed time.

## Request-based error budget example

Suppose 100,000 eligible requests are measured in a period and the SLO is 99.9% successful requests.

- Allowed failure percentage = 0.1%.
- Allowed failed requests = 100,000 × 0.001 = **100 requests**.

The service can have up to 100 failed eligible requests and still meet this simplified target.

## Why error budgets matter

An error budget helps teams balance reliability and delivery speed.

- If the service is comfortably within budget, the team may have room for planned changes.
- If the budget is being consumed quickly, the team may prioritise reliability work and reduce risky releases.
- The team should agree on policies for what happens when the budget is exhausted.

An error budget is not permission to cause failures. It is a way to make reliability trade-offs explicit.

## Practical exercise

Calculate the error budget for:

1. A 99.5% availability SLO over 30 days.
2. A 99.95% availability SLO over 7 days.
3. A 99.9% successful-request SLO with 250,000 eligible requests.

Use:

```text
Error budget = total eligible time or events × (1 - SLO target)
```

For time-based calculations, convert the time window to minutes first. For request-based calculations, use the eligible request count.

1. 99.5% availability SLO over 30 days.
Allowed unavailability:
100%-99.5%=0.5%(0.005)
Total time in 30 days:
30 x 24 x 60 =43,200 minutes
Error budget:
43,200 x 0.005 = 216 minutes (or 3 hours 36 minutes)

2. 99.95% availability SLO over 7 days:
Allowed unavailability:
100% - 99.95% = 0.05% (0.0005)
Total time in 7 days:
7 x 24 x 60 = 10,080 minutes
Error budget:
10,080 x 0.0005 = 5.04 minutes (or 5 minutes 2.4 seconds)

3. 99.9% successful-request SLO with 250,000 eligible requests.
Allowed failure percentage:
100% -99.9% = 0.1% (0.001)
Error budget: 
250,000 x 0.001 = 250 failed requests



## Completion checklist

- [x] I can define an SLI.
- [x] I can define an SLO.
- [x] I can calculate an error budget.
- [x] I can explain the difference between time-based and request-based SLIs.
- [x] I can explain how teams use error budgets to guide reliability decisions.

## Key takeaway

An SLI measures service behaviour, an SLO sets a target for that measurement, and the error budget quantifies how much unreliability the target permits.
