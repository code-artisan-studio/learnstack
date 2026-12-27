---
title: Design a Rate Limiter
sidebar_label: Rate Limiter
sidebar_position: 6
---

A rate limiter decides whether a caller may continue or must slow down. It protects a service from overload, unfair use and attacks such as password guessing. This question often starts as low-level design and then grows into [system design](/docs/system-design/Throttling).

## Agree on the scope

**Ask:**

- What identifies a caller: a user, an API key, an IP address or a tenant?
- What is the limit, and are short bursts allowed?
- Should a rejected caller learn when to try again?
- One server, or many?

**Assume for this solution:** a limit for each key, bursts allowed up to a maximum, a retry time in the answer, and one server.

## Choosing an algorithm

| Algorithm | How it works | Strength | Weakness |
|---|---|---|---|
| **Fixed window** | Count requests in each minute | Very simple | Allows double the limit around the change of minute |
| **Sliding log** | Store the time of every request | Exact | Memory grows with the limit |
| **Sliding counter** | Combine this window's count with part of the last one | Small memory, close to exact | An estimate |
| **Token bucket** | Tokens refill steadily, and each request uses one | Allows controlled bursts, small memory | Two settings to explain |

**The fixed window problem:** with a limit of 100 a minute, a caller can send 100 requests at 0:59 and 100 more at 1:00. That is 200 in about two seconds.

**Token bucket is a good default.** This solution uses it, then adds a sliding log to show that the design can be extended.

## The design

```csharp
public readonly record struct RateLimitResult(bool Allowed, TimeSpan RetryAfter)
{
    public static readonly RateLimitResult Accept = new(true, TimeSpan.Zero);
    public static RateLimitResult Reject(TimeSpan retryAfter) => new(false, retryAfter);
}

public interface IRateLimiter
{
    RateLimitResult TryAcquire(string key);
}
```

Returning a result is better than a plain `bool`, because the caller needs the retry time for its `Retry-After` header. Being rejected is a normal result, so it is not an exception.

## Token bucket

The key idea is that **no timer is needed**. When a request arrives, calculate how many tokens have been added since the last one.

```csharp
public class TokenBucketLimiter : IRateLimiter
{
    private class Bucket(double tokens, long updatedAt)
    {
        public double Tokens = tokens;
        public long UpdatedAt = updatedAt;
    }

    private readonly ConcurrentDictionary<string, Bucket> _buckets = new();
    private readonly double _capacity;
    private readonly double _tokensPerSecond;
    private readonly TimeProvider _clock;

    public TokenBucketLimiter(int capacity, double tokensPerSecond, TimeProvider clock)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(capacity);
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(tokensPerSecond);
        _capacity = capacity;
        _tokensPerSecond = tokensPerSecond;
        _clock = clock;
    }

    public RateLimitResult TryAcquire(string key)
    {
        // A new caller starts with a full bucket.
        Bucket bucket = _buckets.GetOrAdd(key, _ => new Bucket(_capacity, _clock.GetTimestamp()));

        lock (bucket)
        {
            long now = _clock.GetTimestamp();
            double seconds = Math.Max(0, _clock.GetElapsedTime(bucket.UpdatedAt, now).TotalSeconds);

            bucket.Tokens = Math.Min(_capacity, bucket.Tokens + seconds * _tokensPerSecond);
            bucket.UpdatedAt = now;

            if (bucket.Tokens >= 1)
            {
                bucket.Tokens--;
                return RateLimitResult.Accept;
            }

            double wait = (1 - bucket.Tokens) / _tokensPerSecond;
            return RateLimitResult.Reject(TimeSpan.FromSeconds(wait));
        }
    }
}
```

### Decisions to explain

- **Each key has its own lock**, so one busy caller does not slow down the others. `Bucket` is private, so no outside code can lock on it.
- **`GetTimestamp` instead of the date and time.** The system clock can be moved backward or forward. A timestamp only measures elapsed time.
- **Capacity and refill rate are separate.** Capacity 20 with 10 a second means "10 a second on average, with bursts of up to 20".

**Cost:** O(1) time for each request. Memory is O(number of keys).

## Sliding log

This is exact: it allows at most `limit` requests in **any** period of the given length. The cost is storing each accepted request.

```csharp
public class SlidingLogLimiter : IRateLimiter
{
    private readonly ConcurrentDictionary<string, Queue<long>> _accepted = new();
    private readonly int _limit;
    private readonly TimeSpan _window;
    private readonly TimeProvider _clock;

    public SlidingLogLimiter(int limit, TimeSpan window, TimeProvider clock)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(limit);
        ArgumentOutOfRangeException.ThrowIfLessThanOrEqual(window, TimeSpan.Zero);
        _limit = limit;
        _window = window;
        _clock = clock;
    }

    public RateLimitResult TryAcquire(string key)
    {
        Queue<long> times = _accepted.GetOrAdd(key, _ => new Queue<long>());

        lock (times)
        {
            long now = _clock.GetTimestamp();
            while (times.Count > 0 && _clock.GetElapsedTime(times.Peek(), now) >= _window)
                times.Dequeue();

            if (times.Count < _limit)
            {
                times.Enqueue(now);
                return RateLimitResult.Accept;
            }

            // A place opens when the oldest request leaves the window.
            return RateLimitResult.Reject(_window - _clock.GetElapsedTime(times.Peek(), now));
        }
    }
}
```

## The tests

```csharp
public class ManualClock : TimeProvider
{
    private long _ticks;
    public override long TimestampFrequency => TimeSpan.TicksPerSecond;
    public override long GetTimestamp() => Interlocked.Read(ref _ticks);
    public void Advance(TimeSpan time) => Interlocked.Add(ref _ticks, time.Ticks);
}

public class RateLimiterTests
{
    private readonly ManualClock _clock = new();

    [Fact]
    public void Allows_a_burst_then_refills_over_time()
    {
        var limiter = new TokenBucketLimiter(capacity: 3, tokensPerSecond: 2, _clock);

        for (int i = 0; i < 3; i++) Assert.True(limiter.TryAcquire("a").Allowed);

        RateLimitResult rejected = limiter.TryAcquire("a");
        Assert.False(rejected.Allowed);
        Assert.Equal(TimeSpan.FromSeconds(0.5), rejected.RetryAfter);

        _clock.Advance(rejected.RetryAfter);
        Assert.True(limiter.TryAcquire("a").Allowed);
        Assert.False(limiter.TryAcquire("a").Allowed);
    }

    [Fact]
    public void A_long_wait_never_adds_more_than_the_capacity()
    {
        var limiter = new TokenBucketLimiter(3, 2, _clock);
        limiter.TryAcquire("a");
        _clock.Advance(TimeSpan.FromHours(1));

        int allowed = Enumerable.Range(0, 10).Count(_ => limiter.TryAcquire("a").Allowed);

        Assert.Equal(3, allowed);
    }

    [Fact]
    public void Callers_do_not_affect_each_other()
    {
        var limiter = new TokenBucketLimiter(1, 1, _clock);

        Assert.True(limiter.TryAcquire("a").Allowed);
        Assert.False(limiter.TryAcquire("a").Allowed);
        Assert.True(limiter.TryAcquire("b").Allowed);
    }

    [Fact]
    public void Sliding_log_has_no_double_burst_between_windows()
    {
        var limiter = new SlidingLogLimiter(2, TimeSpan.FromMinutes(1), _clock);
        _clock.Advance(TimeSpan.FromSeconds(59));
        Assert.True(limiter.TryAcquire("a").Allowed);
        Assert.True(limiter.TryAcquire("a").Allowed);

        _clock.Advance(TimeSpan.FromSeconds(2)); // a new minute has started
        RateLimitResult rejected = limiter.TryAcquire("a");
        Assert.False(rejected.Allowed);
        Assert.Equal(TimeSpan.FromSeconds(58), rejected.RetryAfter);

        _clock.Advance(rejected.RetryAfter);
        Assert.True(limiter.TryAcquire("a").Allowed);
    }

    [Theory]
    [InlineData(true)]
    [InlineData(false)]
    public void Never_allows_more_than_the_limit_under_load(bool useBucket)
    {
        IRateLimiter limiter = useBucket
            ? new TokenBucketLimiter(100_000, 1, _clock)
            : new SlidingLogLimiter(100_000, TimeSpan.FromMinutes(1), _clock);
        int allowed = 0;

        Parallel.For(0, 400_000, _ =>
        {
            if (limiter.TryAcquire("a").Allowed) Interlocked.Increment(ref allowed);
        });

        Assert.Equal(100_000, allowed);
    }
}
```

The clock does not move during the last test, so the expected number is exact.

## Follow-up: memory for old keys

Each new key adds a bucket that is never removed. An attacker can send millions of made-up keys to use up memory.

- Remove buckets that have been idle long enough to be full again. A full bucket behaves exactly like a new one, so nothing is lost.
- **Be careful with the race:** another thread may hold a bucket that you are removing. Mark it as removed while holding its lock, and have callers get a new one if they see the mark.
- Limit the total number of keys, and prefer verified identities over values the caller can invent.

## Follow-up: several limits at once

A caller may have 10 a second **and** 1,000 a day. Checking one and then the other has a flaw: the first takes a token even when the second rejects the request.

Check both while holding one lock, and take tokens only if all of them allow it.

## Follow-up: many servers

| Option | Strength | Weakness |
|---|---|---|
| Divide the limit between servers | No shared store | Wrong when traffic is uneven |
| **Shared store such as Redis** | One accurate count | A network call for each request |
| Local counts, shared now and then | Fast | Can go over the limit for a short time |

With Redis, reading and updating must happen as **one atomic step**, usually in a Lua script. Otherwise two servers can both take the last token.

**What if Redis is down?** Decide in advance:

- **Allow requests** when availability matters most, as in a public read API.
- **Reject requests** when safety matters most, as in sign-in attempts.
- A local limit as a backup is often the best compromise.

## Using it for security

- Limit sign-in attempts by **account and by IP address**. Limiting only by IP misses attacks from many addresses. Limiting only by account lets an attacker lock out a real user.
- Do not trust a client address from a header unless your own proxy set it.
- Return **429 Too Many Requests** with `Retry-After`.

## In real .NET code

Use the built-in `System.Threading.RateLimiting` package and the ASP.NET Core rate limiting middleware. They include token bucket, fixed window, sliding window and concurrency limiters. Build your own only in an interview, or for a rule they cannot express.

## Common mistakes

- **A background timer for each key** to add tokens.
- **One lock for all callers.**
- **Checking and taking a token in separate steps.**
- **Using whole numbers for tokens**, which loses the partial refill between fast requests.
- **Ignoring old keys** until the interviewer asks.

Previous: [Cache with Expiry](./cache-with-expiry.md) · Next: [Role-Based Access Control](./access-control.md)
