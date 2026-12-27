---
title: Design a Distributed Rate Limiter
sidebar_label: Distributed Rate Limiter
sidebar_position: 2
---

A rate limiter stops one caller from using too much of a service. On one server it is a [short piece of code](../../low-level-design/rate-limiter.md). Across many servers, the hard question is how they share counts without becoming slow or fragile.

## 1. Requirements

**The system must:**

- Limit requests by user, API key, tenant or IP address
- Support several limits, such as 100 a second and 1 million a day
- Allow short bursts
- Tell rejected callers when to try again
- Let operators change limits without a release

**What matters most:**

- It adds less than 5 ms to 99% of requests
- If it fails, it does not take the whole platform down
- Small errors are acceptable. **Ask this.** A limit that protects a server can be approximate, but a limit that affects a bill cannot

## 2. Estimates

Assume 200,000 requests a second at peak, 50 gateway servers and 10 million active callers.

| Quantity | Calculation | Decision |
|---|---|---|
| Checks | 200,000 a second | Probably too many for one Redis server with scripts, so split the keys |
| Memory | 10 million × about 100 bytes = 1 GB | Memory is not the problem |
| Per gateway | 200,000 ÷ 50 = 4,000 a second | Local decisions could remove most network calls |

**What this tells us:** the difficulty is the number of operations and the delay, not the storage.

## 3. API and rules

```text
check(caller, route, cost) -> allowed, retryAfter

429 Too Many Requests
Retry-After: 2
```

A rule looks like this:

| Field | Example |
|---|---|
| Applies to | Tenants on the free plan |
| Route | `POST /search` |
| Limit | 100 a second, with bursts of up to 200 |
| If the store fails | Allow, using the local limit |

Rules are stored in a database. Gateways load them into memory and refresh them often, so a check never waits for that database.

## 4. High-level design

```text
Client -> Gateway -> Service
            |
            +-- 1. Rules in memory
            +-- 2. Shared counters (Redis, split by caller)
            +-- 3. Local limiter, used when Redis is unavailable
```

**Where to put the check?**

| Place | Strength | Weakness |
|---|---|---|
| **Gateway** | Stops traffic early, in one place | Knows little about how costly a request is |
| Each service | Knows the real cost | Repeated work, and the traffic has already arrived |

Use the gateway for general limits, and add a check in a service for its costly operations. Very large attacks must be stopped earlier, at the network edge.

## 5. Deep dives

### Counting correctly

Two gateways can both read "1 left" and both allow a request. Reading and updating must be **one step**. A Redis script runs without interruption, so it solves this.

This is a token bucket. The time comes from Redis, so different gateway clocks do not matter:

```lua
-- KEYS[1]: the caller's bucket
-- ARGV: capacity, tokens added per second, cost of this request
local capacity = tonumber(ARGV[1])
local rate = tonumber(ARGV[2])
local cost = tonumber(ARGV[3])

local time = redis.call('TIME')
local now = tonumber(time[1]) * 1000 + math.floor(tonumber(time[2]) / 1000)

local saved = redis.call('HMGET', KEYS[1], 'tokens', 'at')
local tokens = tonumber(saved[1]) or capacity
local at = tonumber(saved[2]) or now

tokens = math.min(capacity, tokens + math.max(0, now - at) * rate / 1000)

local allowed = 0
local wait = 0
if tokens >= cost then
  tokens = tokens - cost
  allowed = 1
else
  wait = math.ceil((cost - tokens) / rate * 1000)
end

redis.call('HSET', KEYS[1], 'tokens', tostring(tokens), 'at', math.max(now, at))
-- A bucket this old would be full again, so it can be removed.
redis.call('PEXPIRE', KEYS[1], math.ceil(capacity / rate * 1000) + 1000)

return { allowed, wait }
```

- **The expiry cleans up old callers** without a separate job.
- Reject a cost larger than the capacity before calling the script, because it could never succeed.
- For several limits at once, check them all in one script and take tokens only if every one allows it. In a Redis cluster, the keys must be on the same server, so use a hash tag such as `{tenant-42}` in each key.

### Making it faster

A network call for each request costs about 1 ms and puts all the load on Redis. There are three options:

| Option | Accuracy | Network calls |
|---|---|---|
| Ask Redis for each request | Exact, while Redis is healthy | One for each request |
| Count locally, and share totals every second | **Can go over** the limit between updates | Very few |
| **Take tokens in batches** | The average stays within the limit, but a burst can be slightly larger | One for each batch |

With batches, a gateway takes 20 tokens from Redis at once and uses them locally. Redis has already subtracted them, so the average stays within the limit. There are two costs. Tokens held by gateways can be used later, on top of a refilled bucket, so a burst can be larger by the number held. Also, one gateway may hold tokens while another is refusing requests. Use small batches, and expire unused tokens quickly.

**My choice:** ask Redis each time for low limits, where accuracy matters. Use batches for very busy callers.

### One very busy caller

Splitting keys between servers does not help when **one** key is the problem. All its requests go to the same place.

- Batches reduce the calls by 20 times or more.
- Once a caller is over the limit, remember that on the gateway until the retry time. Then attackers cost us almost nothing.

### When Redis is unavailable

Set a short time limit, such as 10 ms, and a [circuit breaker](../Architecture%20Patterns/circuit-breaker.md). Then choose for each rule:

| Choice | When |
|---|---|
| **Allow everything** | Rarely. The service has no protection just when things are going wrong |
| **Use a local limit** | The usual choice. Each of the 50 gateways allows its share, 1/50 of the limit |
| **Reject** | Sign-in attempts and other sensitive actions |

If a Redis server is replaced by its copy, the last few updates may be lost. Callers get a few extra requests, which is acceptable here.

### Several regions

A shared count across continents would add 100 ms to every request. Give each region its own part of the limit, and adjust the parts every few seconds to match the traffic. The total can briefly be wrong. For a strict daily limit, count in one home region.

## 6. Failures and operations

**Measure:**

- Rejections by rule and caller
- Time taken by checks
- How often the local limit is used
- Load on each Redis server

**Release new rules safely.** Run a rule in **report-only mode** first, to see who would be rejected. A wrong rule can cause an outage as serious as any bug.

**Security:**

- Use the verified identity where possible. For IP addresses, trust only the header set by your own proxy.
- Many users can share one IP address, such as an office. Do not make that limit too strict.
- One attacker can use many addresses, so also limit by account for sign-in.

**Help good clients.** Return `Retry-After`, and tell clients to add a random delay. Otherwise they all come back at the same moment.

## Likely follow-ups

| Question | Answer |
|---|---|
| Rate limiting or load shedding? | A rate limit is about one caller's fair share. [Load shedding](../Reliability%20and%20Operations/Load%20Shedding.md) protects a service that is already too busy, whoever is calling |
| Requests with different costs? | Pass a higher `cost`. For AI models, estimate the tokens first, then correct the count afterward |
| Limits for billing? | Use a durable record of usage, not this limiter |

## Summary to say aloud

"The gateway checks an atomic token bucket in Redis, split by caller. Busy callers use batches of tokens to avoid a call for each request. If Redis fails, each gateway falls back to its share of the limit, except for sign-in, which is refused. New rules run in report-only mode first."

Previous: [URL Shortener](./URL%20Shortener.md) · Next: [Notification System](./Notification%20System.md)
