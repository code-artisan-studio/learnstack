---
title: Design an Authorization Service
sidebar_label: Authorization Service
sidebar_position: 5
---

An authorization service answers one question for many other services: may this user do this to this item? Almost every request depends on it, so it must be fast, almost always available, and **never wrong in the dangerous direction**.

For the rules themselves, see [Authorization](../../security/authorization.md) and [the code for role-based access](../../low-level-design/access-control.md). This walkthrough is about running it at scale.

## 1. Requirements

**The system must:**

- Check a permission for a user, an action and an item
- Support roles, groups and sharing
- Work for many tenants
- Record changes and decisions
- Answer "who can access this?" for reviews

**What matters most:**

- A check takes under 10 ms, for 99% of requests
- Availability of 99.99%, or about 4 minutes of downtime a month
- Removed access stops working within a known time. **Agree on the number.** I will use 30 seconds, and immediately for sensitive actions
- When unsure, refuse

## 2. Estimates

Assume 200,000 checks a second at peak, 100 changes a second and 1 billion relationships.

| Quantity | Calculation | Decision |
|---|---|---|
| Reads compared with writes | 2,000 to 1 | Prepare and copy data for reads |
| Storage | 1 billion × 100 bytes = 100 GB | Fits in a modest database, with copies in each region |
| Checks for each page | A list of 50 items needs 50 checks | Support checking in batches |

**What this tells us:** the data is small. The challenge is speed and availability, while still removing access quickly.

## 3. API and data

```text
check(user, action, item, atLeast?)       -> allowed or denied, version
checkMany(user, action, [items])          -> a result for each item
write(add: [...], remove: [...])          -> version
listAccess(item)                          -> users and groups
```

Everything is stored as short **relationships**, the idea behind Google's Zanzibar:

| Item | Relation | Subject |
|---|---|---|
| `document:budget` | `parent` | `folder:plans` |
| `folder:plans` | `editor` | `group:finance` |
| `group:finance` | `member` | `user:kim` |

Rules explain how relations combine, such as "an editor of the parent folder can edit the document". Kim can edit the budget by following three links.

Each write returns a **version**. It is used below to avoid old answers.

## 4. High-level design

### Where should decisions be made?

| Option | Strength | Weakness |
|---|---|---|
| Permissions inside the token | No call needed | Old until the token expires, and tokens grow large |
| A library that reads the database | Simple | Every service needs access to the data, and versions drift apart |
| **Central service** | One place for rules, changes and audit | Everything depends on it |
| Local agent next to each service | Very fast, and survives short outages | Data must be copied to every agent |

**My choice:** a central service in each region, with a small client library that caches answers briefly. Local agents suit rules that need little data, such as roles.

```text
Service + client cache -> Check servers (many, with cache) -> Database replica in the region
                                 ^                                     ^
                                 |                                     |
Admin tools -> Write API -> Main database -> Change stream ------------+
                                 |
                                 +-> Audit log
```

**A check, step by step:**

1. The client library looks in its short cache.
2. A check server looks in its own cache.
3. If needed, it follows relationships in the regional replica, reading several branches at once.
4. It returns the answer and the version of the data it used.

## 5. Deep dives

### Fast checks

- **Cache parts, not only final answers.** "Members of the finance group" is useful for thousands of checks.
- **Send similar checks to the same server** with [consistent hashing](../Traffic%20and%20Sessions/Consistent%20Hashing.md), so that its cache is used well.
- **Merge identical work.** If 500 requests need the same group at once, read it once.
- **Prepare large nested groups in advance.** Following ten levels for each check is too slow.
- **Limit the depth**, and refuse if the limit is reached.

### Removing access quickly

Each cache adds delay, so add them up:

| Layer | Longest delay |
|---|---|
| Copying to the regional replica | 5 seconds, normally less than 1 |
| Check server cache | 15 seconds |
| Client cache | 10 seconds |
| **Total** | **30 seconds** |

Now the promise is a sum that you can explain and monitor. Two rules keep it true:

- **Do not extend a cached answer when it is used**, or a busy entry would never expire.
- **An answer is as old as its oldest part.** If it was built from a group list cached 12 seconds ago, it has only 3 of its 15 seconds left. Otherwise the delays add up again.

The change stream can also clear cached entries early. Treat that as an improvement, **not** as the guarantee, because a message can be late or lost. The time limit is the guarantee.

If a replica falls more than 5 seconds behind, stop using it. Otherwise the promise is broken without anyone knowing.

### Avoiding old answers when it matters

This order of events is dangerous:

1. Sam removes Kim from a folder.
2. Sam adds a secret document to the folder.
3. Kim opens it. An old cache still says that Kim has access.

**Solution:** when content changes, the application asks for the current version and saves it with the document. Each check then says "use data **at least** as new as this version". A server whose cached data is older must read again.

Most checks can use data that is a few seconds old. Sensitive actions, such as changing an administrator, read the latest data directly and skip every cache.

### Availability

If the authorization service is down, everything is down. So:

- Run it in several zones, with enough spare capacity to lose one.
- Keep checks independent of the main database. When it fails, **changes stop but checks continue** from replicas.
- Set a short time limit in the client, and retry once on another server.
- Have few dependencies. In particular, it must not depend on a service that needs it to start.

**What if there is no answer?** Refuse. For low-risk reads, some businesses accept a cached answer that is slightly too old. This must be a decision made in advance for each action, with a strict time limit. **Never turn an error into "allowed".**

Note the conflict: the 30-second promise means that changes made during a database outage cannot take effect. Keep an emergency path, such as blocking a user at sign-in, that does not need this database.

## 6. Failures and operations

**Measure:** check time, errors, cache hit rate, replica delay and the rate of refusals. A sudden rise in refusals usually means a bad rule. **A sudden fall is worse**, because it may mean that everyone is being let in.

**Change rules safely.** A mistake can expose data everywhere at once.

1. Keep rules in version control, with review and tests for what must be refused.
2. Run the new version beside the old one on real traffic, and compare the answers.
3. Release to a few tenants first, with a quick way back.

**Security:**

- **Verify which service is calling**, and which tenants and items it may ask about.
- **Protect the write API most.** Users must not be able to give themselves more access than they have.
- **Record every change** with who made it, and why. For checks, record all refusals and sensitive actions. Recording all 200,000 a second may cost too much, so sample the rest.
- **Emergency access** needs a reason, ends by itself and alerts someone.

## Likely follow-ups

| Question | Answer |
|---|---|
| Show all documents a user can see? | Keep a separate index by user and group, updated from the change stream. Check each result again before opening it |
| One group with a million members? | Do not expand it for each check. Ask "is Kim a member?" with an index |
| Rules based on location or time? | Pass these facts with the check. Do not cache the answer, or include them in the cache key |
| Several regions? | Checks are local. Writes go to one region, so changes take slightly longer to arrive |
| How do services move to it? | Compare its answers with the old checks first, fix the differences, then switch over one service at a time |

## Summary to say aloud

"The data is small, but there are 2,000 reads for each write, so checks run from regional replicas with short caches. The maximum delay for removing access is the sum of those cache times, which is 30 seconds. Sensitive actions skip the caches, and versions prevent old answers after a change. If there is no answer, we refuse."

Previous: [Security Log Pipeline](./Security%20Log%20Pipeline.md) · Next: [Secrets Storage and Rotation](./Secrets%20Storage.md)
