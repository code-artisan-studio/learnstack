---
title: Design a Security Log Pipeline
sidebar_label: Security Log Pipeline
sidebar_position: 4
---

This system collects security events from many customers, detects suspicious behavior and lets analysts investigate. It combines heavy writes, late data and strict separation between customers. The same design works for metrics, audit logs and other streams of events.

## 1. Requirements

**The system must:**

- Receive events from devices, servers and cloud services
- Detect known patterns and raise alerts
- Let analysts search recent events
- Keep older events for investigations

**What matters most:**

- An accepted event is not lost
- Alerts appear within 1 minute of the event **arriving**, for 99% of events
- **One customer can never see another's data**
- Stored events cannot be quietly changed

**Ask:** how long is data kept? Must it stay in one country? How late can events arrive?

## 2. Estimates

From [Capacity Estimation](../Core%20Concepts/Capacity%20Estimation.md), with 1 million devices that each send a 500-byte event every 10 seconds:

| Quantity | Result | Decision |
|---|---|---|
| Events | 100,000 a second, and 300,000 at peak | A partitioned log, such as Kafka or Event Hubs |
| Incoming data | 50 MB a second, and 150 MB at peak | Send and write in batches |
| One day | About 4.3 TB | Compress, and use low-cost storage |
| 30 days, 3 copies | About 390 TB before compression | Keep only recent data in fast search storage |

If one partition handles about 5 MB a second, 150 MB needs 30 partitions. I would start with 64, to leave room for growth.

## 3. API and data

```text
POST /events            (a compressed batch, over TLS)
-> 202 Accepted         once the batch is safely in the log
-> 429 or 503           slow down and try again
```

Each source has its own format, so convert events to one common shape:

| Field | Notes |
|---|---|
| `event_id` | Created by the source, used to remove duplicates |
| `tenant_id` | **Added by us from the verified credential, never read from the event** |
| `event_time` | When it happened, according to the device |
| `received_time` | When it reached us, according to our clock |
| `type`, `user`, `device`, `ip` | Common fields for searches and rules |
| `raw` | The original, for investigations |

Keep both times. Device clocks can be wrong, and attackers may change them.

## 4. High-level design

```text
Devices -> Collectors -> Partitioned log
                              |
          +-------------------+--------------------+
          v                   v                    v
   Archive writer        Search writer        Detection
          |                   |                    |
          v                   v                    v
   Object storage        Search store         Alert service -> Analysts
   (1 year, low cost)    (30 days, fast)
```

1. A **collector** checks the credential, adds the tenant and received time, and writes the batch to the log. Only then does it answer 202.
2. The **log** holds a few days of events. It absorbs peaks, and lets each consumer work at its own speed.
3. **Three separate consumers** archive, index and detect. If search is slow, detection continues.
4. The **alert service** groups related findings and informs analysts.

**Devices also keep a small local buffer.** If the collectors are unavailable, devices send the events later. Tell them to wait a random time, so that they do not all return at once.

## 5. Deep dives

### Choosing the partition key

| Key | Problem |
|---|---|
| Tenant | One very large customer overloads one partition |
| Random | Even, but events for one device are spread out |
| **Tenant and device** | Usually even, and keeps each device's events together |

Detection often needs all events for one **user**, across many devices. The detection step therefore sends events through a second topic, partitioned by tenant and user.

### Detecting patterns when events are late

**Rule:** alert when an account has many failed sign-ins and then a successful one within five minutes. Someone may have guessed the password.

Three things make this harder than it looks:

- **Late events:** a laptop that was offline sends events hours later.
- **Wrong order:** the success may arrive before the failures.
- **Duplicates:** the log can deliver an event twice.

So the rule uses the **event time**, keeps recent events for a while, and checks again whenever one arrives:

```csharp
public record SignIn(string EventId, string Tenant, string User, DateTimeOffset At, bool Succeeded);

public class GuessedPasswordRule(int minFailures, TimeSpan window, TimeSpan allowedDelay)
{
    private class State
    {
        public readonly Dictionary<string, SignIn> Events = [];
        public readonly HashSet<string> Alerted = [];
        public DateTimeOffset Latest = DateTimeOffset.MinValue;
    }

    private readonly Dictionary<(string Tenant, string User), State> _states = [];

    /// <summary>Events that came too late to be checked. Watch this number.</summary>
    public int TooLate { get; private set; }

    /// <summary>Returns the successful sign-ins that have just become suspicious.</summary>
    public List<SignIn> Add(SignIn signIn)
    {
        if (!_states.TryGetValue((signIn.Tenant, signIn.User), out State? state))
            _states[(signIn.Tenant, signIn.User)] = state = new State();

        if (state.Latest > DateTimeOffset.MinValue && signIn.At < state.Latest - allowedDelay)
        {
            TooLate++;
            return [];
        }

        if (!state.Events.TryAdd(signIn.EventId, signIn)) return []; // a duplicate
        if (signIn.At > state.Latest) state.Latest = signIn.At;

        // A late success may still need failures from one window before it.
        DateTimeOffset oldest = state.Latest - allowedDelay - window;
        foreach (SignIn old in state.Events.Values.Where(e => e.At < oldest).ToList())
        {
            state.Events.Remove(old.EventId);
            state.Alerted.Remove(old.EventId);
        }

        return state.Events.Values
            .Where(success => success.Succeeded && !state.Alerted.Contains(success.EventId))
            .Where(success => state.Events.Values.Count(failure => !failure.Succeeded
                && failure.At <= success.At && failure.At >= success.At - window) >= minFailures)
            .Where(success => state.Alerted.Add(success.EventId))
            .ToList();
    }
}
```

The **allowed delay** is a trade-off. A longer one catches more, but uses more memory. Events that are later than this are still archived, and a regular job can run the rules over the archive to find what was missed.

This example shows the idea. A real version also:

- Rejects or corrects times far in the future. Otherwise one wrong clock makes all later events look too late.
- Removes the state of quiet users.
- Saves its state together with its position in the log, so that a restart loses nothing. A stream processor such as Flink does this for you.

### Keeping customers apart

| Layer | Protection |
|---|---|
| Collector | The tenant comes from the credential |
| Log and processing | The tenant is part of every key |
| Search | The query service adds the tenant filter. Users cannot remove it |
| Archive | A separate path and encryption key for each tenant |
| Operators | No standing access. Requests are approved, limited in time and recorded |

Also protect against **noisy neighbors**. One customer sending 100 times more than usual should be limited or moved to its own partitions, without delaying others. Tell them when this happens, because losing security events silently is dangerous.

**How do you prove it works?** Run a constant test that signs in as tenant A and searches for a marked event in tenant B. Raise an urgent alert if it ever finds one.

### Storage at a sensible cost

| Level | Age | Storage | Search time |
|---|---|---|---|
| Hot | Up to 30 days | Search store, split by time and tenant | Seconds |
| Cold | Up to 1 year | Compressed column files in object storage | Minutes |

Splitting by time makes deletion cheap: remove a whole day at once instead of single rows.

To protect the records, use storage that does not allow changes during the retention period, in a separate account from the main system.

### Alerts that people trust

Too many false alarms teach analysts to ignore them all.

- **Group** related findings into one incident. A hundred alerts for one attack should be one item.
- **Give each rule a severity**, and measure how many of its alerts were real.
- **Test new rules on old data** first, then run them silently before they notify anyone.
- **Let analysts mark** false alarms, and use that to improve the rules.

## 6. Failures and operations

| What fails | What happens |
|---|---|
| A collector | The load balancer sends traffic to another |
| The log | Collectors return 503, and devices keep events and retry |
| Search store | Indexing falls behind, then catches up from the log. Detection continues |
| Detection | It restarts from its saved position. Alerts are late, not lost |
| A harmful or broken event | It goes to a dead-letter queue, and does not block the partition |

**Measure:** the delay of each consumer, the time from arrival to alert, rejected and late events, and **sources that have gone quiet**. Silence can mean that an attacker turned off logging.

Send known test events through the whole system all the time, and alert if the expected alert does not appear. This catches failures that other measures miss.

**Remember that this system is a target.** It holds sensitive data from every customer. Treat event contents as untrusted, because attackers can write anything into a log field, including scripts for the analyst's screen.

## Likely follow-ups

| Question | Answer |
|---|---|
| A new threat is published. Were we attacked last month? | Run the new rule over the archive. Mark the results as historical, so that nobody is woken up |
| Data must stay in Europe? | A complete copy of the system in that region. Only account settings are shared |
| How do you reduce cost by half? | Drop or sample low-value events with the customer's agreement, shorten the hot period, and improve compression |
| Can AI help? | It can summarize an incident for an analyst. Log text is untrusted, so [limit what it can do](../../security/ai-agent-security.md) |

## Summary to say aloud

"Collectors add the tenant from the credential and write to a partitioned log before they answer. Archive, search and detection read from it independently, so one failure does not stop the others. Detection uses event time and allows for late data, and a job over the archive covers the rest. Tenants are separated at every layer, and a constant test proves it."

Previous: [Notification System](./Notification%20System.md) · Next: [Authorization Service](./Authorization%20Service.md)
