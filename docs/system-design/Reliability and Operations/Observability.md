---
title: Observability
sidebar_label: Observability
sidebar_position: 3
---

Observability means being able to work out what a system is doing from the data it produces. It answers three questions during an incident: is something wrong, where is it, and why?

## Metrics, logs and traces

| Signal | What it is | Best for | Main cost |
|---|---|---|---|
| **Metrics** | Numbers over time | Alerts and trends | Too many label combinations |
| **Logs** | Records of single events | Details and audits | Storage volume |
| **Traces** | One request's path through services | Finding the slow or failing step | Usually must be sampled |

They work best together. A metric raises the alert, a trace shows which service is slow, and that service's logs explain why. Connect them by including the same **trace ID** everywhere.

OpenTelemetry is a widely supported standard for collecting all three without tying your code to one vendor.

## What to measure

For services, start with four signals:

1. **Latency:** how long requests take. Track successes and failures separately.
2. **Traffic:** how many requests arrive.
3. **Errors:** how many fail.
4. **Saturation:** how full the system is, such as queue length or connection pool use.

### Averages hide problems

Suppose 98 requests take 50 milliseconds and 2 take 5 seconds. The average is about 150 milliseconds, which looks fine. The 99th percentile is 5 seconds, which shows the real problem.

Use percentiles such as p50, p95 and p99. Never average percentiles from several servers, because the result has no meaning. Combine the underlying histograms instead.

## Service level objectives

| Term | Meaning | Example |
|---|---|---|
| **SLI** (indicator) | What you measure | Share of requests that succeed within 300 ms |
| **SLO** (objective) | Your internal target | 99.9% over 30 days |
| **SLA** (agreement) | Your promise to customers, with penalties | 99.5% a month |

The gap between 100% and the objective is the **error budget**. With a 99.9% objective and 10 million requests, 10,000 may fail.

The budget helps teams decide. If plenty is left, release new features. If it is used up, work on reliability first.

| Availability | Downtime allowed in 30 days |
|---|---|
| 99% | 7.2 hours |
| 99.9% | 43 minutes |
| 99.99% | 4.3 minutes |

## Good alerts

- **Alert on what users feel,** such as failed sign-ins. High processor use alone is rarely worth waking someone.
- **Every alert needs an action.** If nobody has to do anything, use a dashboard.
- **Alert on how fast the error budget is being used.** Page someone for a fast burn, and open a ticket for a slow one.
- **Link to instructions** that explain the first checks to make.

Too many alerts are dangerous, because people start to ignore all of them.

## Useful logs

- Write structured logs, such as JSON, so that fields can be searched.
- Include the trace ID, operation, result, duration and tenant ID.
- **Never log passwords, tokens or full personal data.** Remove them before the log leaves the service.
- Keep audit logs separate. They need stricter access, longer storage and protection against changes.

Do not use values such as user IDs as metric labels. Each new value creates another time series, which can overload the metrics system. Put them in logs or traces instead.

## Handling a live incident

1. **Confirm the impact.** Who is affected, and how badly?
2. **Reduce the harm first.** Roll back, turn off a feature or redirect traffic.
3. **Check what changed.** Look at releases, settings and traffic.
4. **Follow the signals.** Go from metrics to traces to logs.
5. **Tell people** what is happening at regular intervals.
6. **Review without blame.** Assign clear actions, including how to detect it sooner.

The most common interview mistake here is searching for the root cause while users are still affected.

## Interview answer (30 seconds)

"I will track latency percentiles, traffic, errors and saturation for each service. The objective is 99.9% of requests succeeding within 300 milliseconds, and I will alert on how quickly we use the error budget. Each request carries a trace ID through every service and into structured logs, so we can go from an alert to the cause quickly. Tokens and personal data are removed before logging."

## Likely follow-ups

- The p99 has doubled but the average is unchanged. What do you check?
- How do you choose an objective for a new service?
- How would you cut the cost of logging without losing what matters?
- How do you trace a request that passes through a queue?
