# Availability, SLAs, SLOs and SLIs

## Overview

**Availability** is the share of time, or of requests, in which a system does its job correctly. Three related terms turn that idea into numbers: an **SLI** (service level indicator) is what you measure, an **SLO** (service level objective) is the target you set for it, and an **SLA** (service level agreement) is a promise to customers with a consequence, such as service credits, if it is missed.

## Why it matters

"The system should be reliable" is not something you can design, test or alert on. "99.9% of checkout requests succeed over 30 days" is. A clear target tells engineers how much redundancy to build, tells on-call when to act, and gives product and engineering a shared way to choose between shipping features and fixing reliability.

It also stops teams from chasing 100%. Each extra nine costs far more in redundancy, process and slower releases, while users often can't notice the gain because their own phone, Wi-Fi or ISP fails more often than the service does.

## How it works

```mermaid
flowchart LR
    M["Measure<br/>SLI: good ÷ total requests"] --> T["Target<br/>SLO: 99.9% over 30 days"]
    T --> C["Contract<br/>SLA: 99.5%, credits if missed"]
    T --> B["Error budget<br/>0.1% ≈ 43 min per 30 days"]
    B -->|budget left| S["Ship features<br/>and experiments"]
    B -->|budget spent| F["Pause risky changes<br/>fix reliability first"]
```

### The three terms

- **SLI:** a measured number, best written as good events ÷ total events, so it runs from 0% to 100%. Examples: the share of requests that don't return a server error, the share answered in under 300 ms, the share of messages processed within 5 minutes.
- **SLO:** a target for an SLI over a time window, such as "99.9% of requests succeed over a rolling 30 days". It is an internal goal; missing it triggers action, not penalties.
- **SLA:** a contract that contains one or more SLOs plus what happens when they're missed. A simple test: if missing the number has no explicit consequence, it's an SLO. SLAs are set looser than the internal SLO, so the team gets warning before the contract is at risk.

### The nines

| Availability | Downtime per year | Downtime per 30 days |
|---|---|---|
| 99% | 3.65 days | 7.2 hours |
| 99.9% | 8.76 hours | 43.2 minutes |
| 99.95% | 4.38 hours | 21.6 minutes |
| 99.99% | 52.6 minutes | 4.32 minutes |
| 99.999% | 5.26 minutes | 25.9 seconds |

Availability can be **time-based** (minutes the service was up ÷ total minutes) or **request-based** (successful requests ÷ valid requests). Request-based is usually better for busy services, because it weights an outage by how many users it hit.

### Error budgets and burn rate

The **error budget** is 100% minus the SLO. A 99.9% SLO over 30 days allows 0.1% failure: about 43 minutes of full outage, or 10,000 failed requests out of 10 million. While budget remains, the team can ship, run experiments and do risky migrations. When it runs out, a written **error budget policy** applies, for example pausing non-urgent releases and putting reliability work first until the service is back within its SLO.

**Burn rate** is how fast the budget is being spent compared with the steady pace that would use it up exactly at the end of the window. A burn rate of 1 is on track. A burn rate of 14.4 for one hour spends 2% of a 30-day budget (14.4 × 1 h ÷ 720 h = 0.02). Alerting on burn rate over a long and a short window together catches sudden outages quickly and slow leaks eventually, without paging on every brief blip.

### Combining components

- **In series** (a request needs every part): multiply. Three dependencies at 99.9% each give 0.999³ ≈ 99.7%. A service can't be more available than what it hard-depends on.
- **In parallel** (any one replica is enough): 1 − (chance that all fail). Two independent replicas at 99% give 1 − 0.01² = 99.99%. Real failures are often correlated (same region, same bad deploy), so the true figure is lower.
- **From failure and repair times:** availability = MTBF ÷ (MTBF + MTTR), where MTBF is the mean time between failures and MTTR the mean time to recover. Failing once every 720 hours and taking 1 hour to recover gives 720 ÷ 721 ≈ 99.86%. Faster recovery is often cheaper than preventing every failure.

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Higher SLO (more nines) | Fewer, shorter outages for users | Much more redundancy, slower releases, higher cost per nine |
| Lower SLO | Faster feature work, cheaper infrastructure | More visible failures; may fall below what users expect |
| Request-based SLI | Weights outages by how many users were hit | Needs good request metrics; noisy at low traffic |
| Time-based SLI | Simple to measure and explain | Treats a quiet-hour blip like a peak-hour outage |
| Short SLO window (e.g. 7 days) | Reflects recent changes quickly | One bad day dominates; budget swings a lot |
| Long SLO window (e.g. 30 days) | Smooths noise, fits planning cycles | A big incident weighs on the budget for weeks |
| Tight SLA | Strong promise to customers | Financial risk; less margin under the internal SLO |

## When to use it

- **Define SLIs and SLOs** for every user-facing service, and for internal platforms other teams depend on, such as databases, queues and auth. Start with a handful: availability and latency for request-driven services, freshness and completeness for data pipelines.
- **Pick targets from user needs and business cost**, not from today's dashboards. An internal reporting tool may be fine at 99%; a payment API may need 99.95% or more.
- **Offer an SLA** only when customers pay for or rely on a contract, and keep it below the internal SLO.
- **Skip formal SLOs** for prototypes and low-stakes internal tools, where basic monitoring is enough.

## Common pitfalls

- **Aiming for 100%:** impossible, and it blocks every change. Leave room to fail and use it on purpose.
- **Measuring from the wrong place:** server-side metrics miss failures in DNS, load balancers and client networks. Add measurements closer to users, such as load balancer logs or synthetic probes.
- **Counting only errors:** a request that succeeds after 30 seconds has still failed the user. Add a latency SLI based on percentiles.
- **Too many SLOs:** dozens of targets means none of them drive decisions. Keep a few per service, tied to what users notice.
- **Ignoring dependencies:** promising 99.99% while relying on three services at 99.9% doesn't add up. Do the series maths, or add redundancy and graceful degradation.
- **SLOs nobody acts on:** without an error budget policy and burn-rate alerts, an SLO is just a dashboard.
- **Over-delivering for years:** if a service runs far above its SLO, other teams quietly start depending on that level, and a normal outage then breaks them.

## Examples

- **Public API:** SLI = share of valid requests that return a non-5xx response within 500 ms, measured at the load balancer. SLO = 99.9% over 28 days. The SLA promises 99.5% per month, with service credits below that.
- **Data pipeline:** SLI = share of hourly batches that land in the warehouse within 2 hours. SLO = 99% over 30 days. When the budget runs low, the team pauses schema changes and fixes flaky jobs first.
- **Checkout with dependencies:** checkout calls payments, inventory and pricing, each at 99.95%, which combine to about 99.85%, below the 99.9% target. The team caches prices and queues orders when inventory is slow, leaving payments as the only hard dependency.
- **Release gating:** a bad deploy spends 60% of a service's monthly budget in one afternoon. As the policy says, feature releases pause and the team adds a canary stage and faster rollback first.

## Related topics

[Latency vs throughput](02-latency-vs-throughput.md) · [Scalability](01-scalability.md) · [Replication](../03-data-and-storage/03-replication.md) · [Load balancing](../02-building-blocks/02-load-balancing.md) · Timeouts, retries and exponential backoff · Circuit breakers and bulkheads · Observability: logs, metrics and traces · Deployment strategies · Backups and disaster recovery

## Recap

- Availability is the share of time or requests in which a system works correctly, usually expressed in nines.
- An SLI is what you measure (good ÷ total), an SLO is the internal target, and an SLA is a contract with consequences, set looser than the SLO.
- The error budget (100% − SLO) turns reliability into a shared budget for releases and risk, backed by a policy and burn-rate alerts.
- Components in series multiply their availability; parallel redundancy raises it, but only if failures are truly independent.
- Set targets from what users need and what each nine costs, never 100%, and measure latency as well as errors.
