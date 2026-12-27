---
title: Message Queues and Delivery Guarantees
sidebar_label: Message Queues and Delivery
sidebar_position: 2
---

A message queue lets one service hand work to another without waiting for it. The hard part is not sending messages. It is dealing with ones that arrive twice, out of order or never.

## Why use a queue

- **Absorb peaks.** Work waits in the queue instead of overloading the service.
- **Separate failures.** The sender keeps working while the receiver is down.
- **Respond quickly.** Accept the request now and do the slow part later.

The cost is more moving parts, delayed results and harder debugging. If the caller needs the answer immediately, a direct call is simpler.

## Queue, topic or log

| Type | Who gets each message | Kept after processing? | Examples |
|---|---|---|---|
| **Queue** | One consumer | No | Azure Service Bus queues, RabbitMQ, Amazon SQS |
| **Topic** ([pub-sub](/docs/system-design/Pub-Sub%20Model)) | Every subscriber | No | Azure Service Bus topics, Amazon SNS |
| **Partitioned log** | Every consumer group, each at its own position | Yes, for a set time | Kafka, Azure Event Hubs |

**How to choose:**

- Tasks that need individual handling and retries: a queue.
- One event that several services care about: a topic.
- Very high volume, or a need to read old events again: a log.

## Delivery guarantees

| Guarantee | Meaning | Risk |
|---|---|---|
| **At most once** | Never delivered twice | Messages can be lost |
| **At least once** | Never lost once accepted | Messages can arrive twice |
| **Exactly once** | One effect for each message | Only possible within limits |

At least once is the usual choice. Here is why duplicates happen: a consumer finishes the work, then crashes before confirming. The queue cannot know the work was done, so it delivers the message again.

Some platforms offer exactly-once processing **inside their own system**. It does not extend to outside effects, such as sending an email. In practice, combine at-least-once delivery with a consumer that handles duplicates.

## Handling duplicates

1. Give every message a unique ID.
2. In **one database transaction**, record the ID and apply the change.
3. If the ID is already recorded, confirm the message and skip it.

If both steps are not in the same transaction, a crash between them causes either a lost or a repeated change.

Better still, make the change naturally repeatable. "Set the status to paid" is safe to run twice. "Add 10 to the balance" is not.

## The outbox pattern

A service must save an order **and** publish an event. If it crashes between the two, the systems disagree.

1. In one transaction, save the order and add the event to an `outbox` table.
2. A separate process reads the table and publishes each event.
3. It marks the event as sent.

A crash after publishing but before marking sends the event twice, so consumers must still handle duplicates.

## Ordering

Keeping everything in one global order limits you to one consumer at a time. Usually you only need order **within one entity**, such as one account.

Use the entity's ID as the partition key or session ID. Messages for one account stay in order, while different accounts are processed in parallel. Watch for one very busy key, which can overload its partition.

## When processing fails

- **Temporary failure:** retry with increasing delays.
- **Permanent failure:** after a few attempts, move the message to a **dead-letter queue** so that it does not block the rest.
- **Afterward:** alert on the dead-letter queue, fix the cause, then send the messages through again.

A dead-letter queue that nobody checks is just a slower way to lose data.

## What to monitor

| Measure | What it tells you |
|---|---|
| Age of the oldest message | How far behind you are. The best single alert |
| Queue length or consumer lag | Whether consumers are keeping up |
| Dead-letter count | Whether something is broken |
| Processing time and failure rate | Why you are falling behind |

If the delay keeps growing, add consumers. With a partitioned log, extra consumers beyond the number of partitions stay idle. If you still cannot keep up, apply [backpressure](/docs/system-design/Backpressure) or [shed load](/docs/system-design/Load%20Shedding).

## Interview answer (30 seconds)

"I will put a queue between the API and the workers to absorb peaks. Delivery is at least once, so each message has an ID, and the worker saves that ID in the same transaction as its change. I need order only within an account, so the account ID is the partition key. Failed messages go to a dead-letter queue, and I will alert on the age of the oldest message."

## Likely follow-ups

- Why is exactly-once delivery so difficult?
- What happens if a consumer crashes halfway through?
- When would you choose Kafka over a traditional queue?
- How do you replay a day of events without repeating side effects?
