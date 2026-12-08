# Module 2: Observability

## Objective

Explain the three pillars of observability and use the four golden signals to guide an incident investigation.

## What is observability?

Observability is the ability to understand a system's internal state by examining the telemetry it produces. Monitoring helps show whether known conditions are healthy; observability helps investigate unfamiliar or complex behaviour by exploring telemetry and asking questions.

## The three pillars

### 1. Logs

Logs are timestamped records of events. They often contain details such as the event, severity, component, and context.

Examples:
- A user sign-in succeeded.
- A database connection timed out.
- An application returned an exception.

Logs are useful when you need event details and diagnostic context.

### 2. Metrics

Metrics are numerical measurements collected over time. Examples include CPU percentage, memory use, request count, request duration, and failure rate.

Metrics are useful for identifying trends, sudden changes, and threshold breaches.

### 3. Traces

A distributed trace follows a request as it travels through components or services. A trace is often made up of spans, where each span represents an operation and its timing.

For example, an online order might travel through a web frontend, order service, payment service, and database. A trace can help identify which operation is slow.

## Quick comparison

| Pillar | Helps answer | Example |
|---|---|---|
| Logs | What events happened? | Payment service recorded a timeout |
| Metrics | How much, how often, or how long? | 8% of requests failed |
| Traces | Where did a request spend its time? | Payment dependency took 4 seconds |

Use the three together. A metric may reveal a spike in failures; logs can show the error details; traces can reveal which dependency contributed to the delay.

## The four golden signals

1. **Latency:** How long requests take. Consider successful and failed requests separately because fast failures can make an overall average look deceptively good.
2. **Traffic:** How much demand the system receives, such as requests per second or transactions per minute.
3. **Errors:** The rate or number of requests that fail, including application errors and unexpected responses.
4. **Saturation:** How close a resource or system is to its usable capacity, such as CPU, memory, connection pools, or queue capacity.

## Incident investigation: where should you start?

There is no single fixed order for every incident. Start by establishing user impact:

1. Are users unable to complete important actions? Check availability and errors.
2. Are successful requests unusually slow? Check latency.
3. Has demand changed? Check traffic.
4. Is a resource or dependency at capacity? Check saturation.
5. Use logs and traces to investigate the cause, then confirm whether the corrective action improved the user experience.

Avoid reacting to every metric movement. Compare with a baseline, assess impact, and investigate meaningful changes.

## Practical exercise

Use a hypothetical online shop:

- Users report that checkout is slow.
- Request volume has doubled.
- Some payment requests fail.
- The payment dependency has high response time.

For each observation, identify the golden signal:
- Slow checkout: latency.
- Doubled request volume: traffic.
- Failed payment requests: errors.
- Payment service or connection pool near capacity: saturation.

Then explain which logs and traces you would inspect to find the cause.
### Investigation: Logs and Traces

To find the cause of the checkout and payment issues, I would inspect the following logs and traces:

**Logs to inspect:**
- Checkout application logs to identify errors during checkout.
- Payment service logs to investigate failed payment requests.
- Database logs to identify slow database queries.
- Error logs to check for exceptions and application failures.

**Traces to inspect:**
- Checkout request traces to identify where the request is slowing down.
- Payment service traces to investigate delays in payment processing.
- Database traces to identify slow database operations.
- External dependency traces to determine whether the payment provider is causing delays.

By comparing logs, traces, and metrics, I can identify the source of the problem and determine the appropriate solution.

## Completion checklist

- [x] I can define logs, metrics, and traces.
- [x] I can explain latency, traffic, errors, and saturation.
- [x] I can describe why user impact should guide an incident investigation.
- [x] I completed the scenario exercise.

## Key takeaway

Logs provide event detail, metrics show numerical behaviour over time, and traces show the path and timing of requests. The four golden signals help focus attention on user-facing reliability and system capacity.
