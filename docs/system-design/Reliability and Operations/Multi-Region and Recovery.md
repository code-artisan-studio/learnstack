---
title: Multi-Region Design and Disaster Recovery
sidebar_label: Multi-Region and Recovery
sidebar_position: 5
---

Running in more than one region protects a system when a whole location fails, and it can bring data closer to users. It also adds cost and difficult data problems, so start by asking whether you need it.

## Start with two targets

| Target | Question it answers | Example |
|---|---|---|
| **RPO** (recovery point objective) | How much recent data can we lose? | 5 minutes |
| **RTO** (recovery time objective) | How long can we be down? | 1 hour |

Set these with the business, for each part of the system. Payments may need almost no data loss, while a recommendation service can be rebuilt later.

## Zones before regions

A region usually contains several **availability zones**, which are separate locations with their own power and network. They are close enough to copy data synchronously.

Using several zones covers many failures for much less cost and effort. Do that first, then add regions if you need to survive the loss of a whole region, meet data location rules, or serve distant users faster.

## Choosing a strategy

| Strategy | What runs in the second region | Recovery time | Cost |
|---|---|---|---|
| **Backup and restore** | Nothing, only stored backups | Hours or more | Lowest |
| **Pilot light** | Data is copied, and servers are off or minimal | Tens of minutes | Low |
| **Warm standby** | A smaller working copy | Minutes | Medium |
| **Active-active** | Full service in both | Close to zero | Highest |

Times are typical, not guaranteed. Only a real test tells you yours.

## The data problem

Servers are easy to copy. Data is not, because of the distance.

| Copy method | Data loss if a region fails | Effect on writes |
|---|---|---|
| **Synchronous** | None for confirmed writes | Each write waits for the other region |
| **Asynchronous** | Recent writes may be lost | Fast |

A round trip between distant regions can add tens of milliseconds or more to every synchronous write. That is why many systems copy synchronously between zones and asynchronously between regions.

See [Data Replication](/docs/system-design/Data%20Replication) and [Strong Consistency](/docs/system-design/Strong%20Consistency) for more detail.

## Writes in active-active systems

If two regions can change the same record, they will eventually conflict. In order of preference:

1. **Give each record a home region.** All its writes go there. This avoids conflicts and is the simplest option.
2. **Use a database that agrees across regions.** Data stays consistent, but writes are slower.
3. **Allow conflicts and resolve them.** "Last write wins" is easy but silently discards data. Merging needs rules that fit the business.

## Failing over

1. **Detect** the failure from several locations, so that one bad network link does not trigger it.
2. **Decide** whether to switch. Automatic is faster, while a person can avoid a harmful false alarm.
3. **Stop writes to the old primary.** Otherwise both regions may accept changes, which is called **split brain**.
4. **Promote** the copy in the healthy region.
5. **Redirect traffic** using DNS or a global load balancer. DNS changes take time, because clients keep old answers.
6. **Check** the results, then plan the return carefully. Returning is often riskier than leaving.

Make sure the healthy region can handle **all** the traffic. If two regions each run at 70% capacity, neither can cover for the other.

## Hidden dependencies

A second region does not help if both rely on something in the first. Check:

- Sign-in and identity services
- Secrets and encryption keys
- DNS and settings
- The deployment pipeline and monitoring tools
- Third-party services

## Replication is not a backup

Replication copies mistakes too. If someone deletes a table, or ransomware encrypts it, every copy changes within seconds.

Keep separate backups that cannot be altered, store them under different access rights, and **practice restoring them**. A backup that has never been restored is only a hope.

## Interview answer (30 seconds)

"First, I would agree on how much data we can lose and how long we can be down. For 5 minutes of data and 1 hour of downtime, I would use several zones in the main region, asynchronous copies to a warm standby in another, and separate backups. Active-active would recover faster, but the cost and write conflicts are not justified by these targets. I would test the switch every quarter."

## Likely follow-ups

- How do you prevent split brain?
- What happens to writes that were not copied before the failure?
- How do you keep one customer's data inside their country?
- How would you test failover safely in production?
