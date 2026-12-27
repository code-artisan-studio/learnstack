---
title: Capacity Estimation
sidebar_label: Capacity Estimation
sidebar_position: 2
---

Capacity estimation is quick arithmetic that shows how big a system needs to be. The numbers only need to be roughly right. What matters is the decision each one leads to.

## Numbers to remember

| Fact | Rounded value |
|---|---|
| Seconds in a day | 86,400, or about 100,000 |
| Seconds in a month | About 2.5 million |
| 1 million requests a day | About 12 a second |
| 1 KB × 1 million | 1 GB |
| 1 KB × 1 billion | 1 TB |

Typical delays, which vary by hardware and provider:

| Action | Rough time |
|---|---|
| Read from memory | 100 nanoseconds |
| Random read from an SSD | 100 microseconds |
| Round trip inside one data center | 0.5 milliseconds |
| Round trip between continents | 100 milliseconds or more |

The useful lesson is the size of the gaps. One call between continents costs as much as hundreds of calls inside a data center.

## The method

1. **Requests per second:** daily users × actions per user ÷ 100,000.
2. **Peak:** multiply by 2 to 5, depending on how uneven the traffic is.
3. **Storage:** new items per day × size × days kept × number of copies.
4. **Bandwidth:** requests per second × response size.
5. **Memory for a cache:** the size of the items that are read often.

State each assumption aloud and let the interviewer correct it.

## Example 1: URL shortener

Assume 100 million new links a month, 100 reads for each write, 500 bytes per link, and links kept for 5 years.

| Quantity | Calculation | Result |
|---|---|---|
| Writes | 100 million ÷ 2.5 million seconds | 40 a second |
| Reads | 40 × 100 | 4,000 a second |
| Links stored | 100 million × 60 months | 6 billion |
| Storage | 6 billion × 500 bytes | 3 TB for one copy |

**What this tells us:** writes are light and storage is modest. Reads are the main load, so caching matters more than splitting up the data.

## Example 2: security event ingestion

Assume 1 million devices, each sending a 500-byte event every 10 seconds, kept for 30 days.

| Quantity | Calculation | Result |
|---|---|---|
| Events | 1 million ÷ 10 | 100,000 a second |
| Incoming data | 100,000 × 500 bytes | 50 MB a second |
| Peak at 3 times | 50 MB × 3 | 150 MB a second |
| Storage per day | 50 MB × 86,400 | About 4.3 TB |
| 30 days, 3 copies | 4.3 TB × 30 × 3 | About 390 TB |

**What this tells us:** this is a write-heavy system. It needs a partitioned log to absorb peaks, writes in batches, compression, and cheaper storage for older data. A single relational database is not a sensible starting point.

## Link each number to a decision

| If you find | Consider |
|---|---|
| Far more reads than writes | Caching and read replicas |
| Heavy, steady writes | Partitioning, batching and append-only storage |
| Peaks far above the average | A queue, autoscaling and [throttling](/docs/system-design/Throttling) |
| Large files or responses | Object storage and a [content delivery network](/docs/system-design/Content%20Delivery%20Network) |
| Small numbers everywhere | A simple design with one database and a replica |

The last row matters. Showing that a system is small, and keeping it simple, is a strong answer.

## Common mistakes

- **Calculating things you never use.** If a number does not affect the design, skip it.
- **False precision.** "About 40 a second" is better than "38.58".
- **Mixing up bits and bytes.** Network speed is usually in bits, storage in bytes. Divide by 8 to convert bits to bytes.
- **Using only the average.** Systems fail at the peak.
- **Forgetting copies, indexes and growth** when estimating storage.

## Interview answer (30 seconds)

"I will estimate only what affects the design. With 100 million new links a month, that is about 40 writes a second, and at 100 reads per write, about 4,000 reads a second. Five years of data is around 3 TB. So the write side is simple, and I will focus on making reads fast with a cache."

## Practice

1. A chat app has 50 million daily users who each send 40 messages of 200 bytes. Find the messages per second and the storage per day.
2. A photo service receives 5 million photos a day at 2 MB each. Find the storage for one year with 3 copies.

**Answers:** (1) 2 billion messages a day, so about 20,000 a second, and 400 GB a day. (2) 10 TB a day, so about 11 PB a year with 3 copies.
