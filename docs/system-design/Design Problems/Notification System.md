---
title: Design a Notification System
sidebar_label: Notification System
sidebar_position: 3
---

A notification system sends messages by push, email and text message for many other services. The main difficulties are unreliable outside providers, avoiding duplicates, and keeping urgent messages fast when there are millions of others.

## 1. Requirements

**The system must:**

- Accept requests from other internal services
- Send by push, email and text message
- Respect user preferences and quiet hours
- Support urgent messages, such as sign-in codes, and large campaigns
- Show the status of each message

**What matters most:**

- Accepted messages are not lost
- Sign-in codes are handed to the provider within 5 seconds, for 99% of messages
- Duplicates are rare. **We cannot promise zero**, as explained below

## 2. Estimates

Assume 100 million notifications a day.

| Quantity | Calculation | Decision |
|---|---|---|
| Average | 100 million ÷ 100,000 seconds = 1,000 a second | A queue and a group of workers |
| Peak | 5 times, or 5,000 a second | Workers scale with the queue |
| One campaign | 10 million users at once | Must never delay a sign-in code |
| Records | 100 million × 1 KB = 100 GB a day | Keep details for 30 days, then only totals |

**What this tells us:** the volume is moderate. **Separating urgent from bulk** messages matters more than speed.

## 3. API and data

```text
POST /notifications
Idempotency-Key: order-1841-shipped
{
  "userId": "u-77",
  "type": "order_shipped",
  "data": { "orderId": "1841" }
}
-> 202 Accepted { "id": "n-501" }
```

- The caller sends a **type**, not a finished message. Templates, languages and channels are decided in one place.
- **202** means "saved, and will be sent", not "delivered".

| Table | Main columns |
|---|---|
| `notifications` | `id`, `source`, `idempotency_key`, `user_id`, `type`, `data` |
| `deliveries` | `id`, `notification_id`, `channel`, `status`, `attempts`, `lease_until` |
| `preferences` | `user_id`, `type`, `channel`, `enabled` |

One notification can have several deliveries, one for each channel. Email may succeed while push fails, so each has its own status.

## 4. High-level design

```text
Services -> Notification API -> Database (notification + outbox)
                                    |
                                    v
                                 Planner: preferences, template, channels
                                    |
              +---------------------+---------------------+
              v                     v                     v
        Urgent queues         Normal queues          Bulk queues
              |                     |                     |
              +---------> Workers for each channel <------+
                                    |
                                    v
                      Push, email and text providers
                                    |
                     status callbacks -> Status service
```

1. The API checks the request and saves it with an **outbox** record in one transaction. Then it answers 202.
2. The planner reads the outbox, checks preferences and creates a delivery for each channel.
3. Workers take deliveries from a queue and call the provider.
4. The provider later reports whether the message arrived.

The [outbox pattern](../Messaging/Message%20Queues%20and%20Delivery.md) matters here. Without it, a crash between saving and sending to the queue loses the message.

## 5. Deep dives

### Avoiding duplicates

Duplicates can come from three places, and each needs its own defense.

**1. The calling service retries.** A unique key makes the second request harmless:

```sql
INSERT INTO notifications (id, source, idempotency_key, user_id, type)
VALUES (:id, :source, :key, :user_id, :type)
ON CONFLICT (source, idempotency_key) DO NOTHING;
-- 0 rows inserted: return the notification that already exists
```

**2. The queue delivers a message twice.** A worker must **claim** the delivery before sending. The claim ends after a minute, so that another worker can continue after a crash:

```sql
UPDATE deliveries
SET status = 'sending', attempts = attempts + 1, lease_until = :now + 60
WHERE id = :id
  AND (status = 'pending' OR (status = 'sending' AND lease_until <= :now));
-- 0 rows changed: another worker has it, or it is finished
```

**3. The provider's answer is lost.** We call the provider, and the connection fails. Was the message sent? **We cannot know.**

- If the provider accepts an idempotency key, send the delivery ID. This solves the problem, for as long as the provider remembers keys.
- If not, choose for each type. For a sign-in code, **send again**, because a duplicate does little harm. For a marketing message, **do not**.

This is why the honest promise is "rarely twice", not "exactly once".

### Keeping urgent messages fast

A campaign puts 10 million messages in a queue. At 5,000 a second, that takes more than 30 minutes. A sign-in code behind them would be useless.

- **Separate queues and separate workers** for urgent, normal and bulk messages. Sharing workers would bring the problem back.
- **Reserve part of the provider's limit** for urgent messages. Otherwise a campaign can use all of it.
- **Give messages an expiry time.** Do not send a sign-in code that is no longer valid.

A campaign request should not create 10 million rows in one step. Split the audience into groups of about 1,000 users, and let workers process each group. After a crash, continue with the groups that are not finished.

### Provider problems

| Problem | Response |
|---|---|
| Temporary error | Retry with growing, slightly random delays |
| Permanent error, such as a wrong address | Do not retry. Mark the address as invalid |
| "Too many requests" | Slow down for that provider, and follow its retry time |
| Full outage | Open a [circuit breaker](../Architecture%20Patterns/circuit-breaker.md), and use a second provider for urgent messages |

Continuing to send to invalid addresses harms your reputation with email providers, and then your valid messages go to spam.

### Preferences and quiet hours

Check preferences **just before sending**, not only when planning. A user may unsubscribe while a campaign is running.

For quiet hours, use the user's time zone and set a later send time. Security messages, such as "your password was changed", ignore quiet hours and cannot be turned off.

## 6. Failures and operations

**Measure:**

| Measure | Why |
|---|---|
| Age of the oldest message, for each queue | The best sign of a delay |
| Time from request to provider, for urgent messages | The main promise |
| Success rate by provider and channel | Finds a provider problem quickly |
| Messages that failed for good | Someone must look at them |

**Security and privacy:**

- **Control which service may send which type.** Otherwise one compromised service could send convincing fake messages to everyone.
- **Keep private details off the lock screen.** Say "You have a new message", not the content.
- **Never write sign-in codes to logs.**
- **Limit text messages** by user, number and country. Attackers can request messages to numbers that earn them money.
- **Verify status callbacks** with a [signature](../../security/cryptography.md#worked-problem-verify-a-webhook).

**If the database fails**, the API cannot accept messages safely, so it returns an error and callers retry. That is better than accepting messages that we may lose.

## Likely follow-ups

| Question | Answer |
|---|---|
| Combine many messages into one? | Hold them by user and type for a short time, then send a summary |
| Messages in order? | Usually not needed. If it is, partition by user |
| Scheduled messages? | Store the send time, and have a job move due messages to the queue |
| In-app notifications? | Another channel: save it to an inbox, and push it over a live connection if the user is online |

## Summary to say aloud

"The API saves the request and an outbox record together, so accepted messages are not lost. Urgent and bulk messages have separate queues, workers and provider limits. Unique keys and claims prevent most duplicates. The one case left is a lost answer from a provider, where I choose for each type whether to send again."

Previous: [Distributed Rate Limiter](./Distributed%20Rate%20Limiter.md) · Next: [Security Log Pipeline](./Security%20Log%20Pipeline.md)
