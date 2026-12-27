---
title: Design a URL Shortener
sidebar_label: URL Shortener
sidebar_position: 1
---

A URL shortener turns a long address into a short one, and sends visitors to the original. The problem is small, which makes it ideal for learning the full method. Every other walkthrough follows the same steps.

## 1. Requirements

**The system must:**

- Create a short link for a long URL
- Send visitors from the short link to the long URL
- Let links expire, and let owners delete them
- Count clicks

**Out of scope:** custom domains and detailed reports.

**What matters most:**

- Redirects are fast: under 50 ms on the server, for 99% of requests
- Redirects stay available, even when creating links does not
- A link never leads to the wrong place

The second point is a useful insight: **reading and creating have different needs**, so a failure in one should not stop the other.

## 2. Estimates

From [Capacity Estimation](../Core%20Concepts/Capacity%20Estimation.md), with 100 million new links a month and 100 reads per write:

| Quantity | Result | Decision |
|---|---|---|
| Writes | 40 a second | One main database can handle this |
| Reads | 4,000 a second, perhaps 12,000 at peak | Use a cache |
| Links after 5 years | 6 billion | Codes need at least 6 characters, and more is safer |
| Storage | 3 TB for one copy | Large but manageable. Splitting the data can wait |

## 3. API and data

```text
POST /links        { "url": "https://...", "expiresAt": "..." }
                   Idempotency-Key: 7c1e...
  -> 201           { "code": "aB3xK9q", "shortUrl": "https://sho.rt/aB3xK9q" }

GET /aB3xK9q       -> 302, Location: https://...
DELETE /links/aB3xK9q
```

| Column | Notes |
|---|---|
| `code` | Primary key |
| `long_url` | Checked and limited in length |
| `owner_id` | Needed for deleting and for limits |
| `created_at`, `expires_at` | |
| `status` | Active, deleted or blocked |

Almost every read is a lookup by `code`. A key-value store would work well, and so would a relational database at this size. I would choose the one the team already runs.

**301 or 302?** A 301 is permanent, so browsers may remember it and stop asking us. That reduces load, but we lose click counts and cannot change or block the link for those users. **Use 302**, because we need control.

## 4. High-level design

```text
Create:   Client -> Load balancer -> Link API ------> Database (main)
                                                          |
                                                          v
Visit:    Client -> Load balancer -> Redirect API -> Cache -> Database (replicas)
                                          |
                                          +--> Queue -> Click counter -> Reports store
```

**A visit, step by step:**

1. The redirect API looks for the code in the cache.
2. If it is missing, it reads a replica and saves the answer in the cache.
3. If the link is active, it returns a 302. Otherwise, it returns 404 or 410.
4. It adds a click event to a queue, **without waiting** for the result.

Creating and visiting are separate services, so they can be scaled and released on their own.

## 5. Deep dives

### How to create codes

| Option | Strength | Weakness |
|---|---|---|
| Hash the URL, keep the first characters | Same URL gives the same code | Collisions must be handled, and two owners would share one link |
| Counter, written in base 62 | No collisions, short codes | Needs a shared counter, and anyone can guess the next link |
| **Random code** | No coordination, hard to guess | Needs a check for collisions |

**I choose random codes.** With 62 characters and 7 positions there are 62⁷, or about 3.5 trillion, codes. With 6 billion used, the chance that a new code is taken is about 0.2%. Trying again is cheap.

Do not check first and then insert, because two servers could pick the same code in between. Let the primary key decide:

```sql
INSERT INTO links (code, long_url, owner_id, status)
VALUES (:code, :long_url, :owner_id, 'active')
ON CONFLICT (code) DO NOTHING;
-- 0 rows inserted means that the code is taken: generate another one
```

A random code is hard to guess, but it is **not** access control. Private content still needs a sign-in.

### Making reads fast

- **Caching works well here**, because links rarely change and a few are very popular. Keeping 10 million popular links at 500 bytes takes about 5 GB.
- **Unknown codes** would reach the database each time. Cache "not found" for a short time too.
- **One viral link** could overload a single cache server. Keep the hottest links in the memory of each redirect server for a few seconds.
- **A new link** may not have reached the replica yet. Put it in the cache when it is created. If a code is still not found, try the main database once before answering 404, with a limit on such reads.

### Deleting and blocking links

If the cache keeps a link for an hour, a blocked link still works for an hour. Remove it from the shared cache when the status changes, and keep the time in local memory to a few seconds.

There is one more race: a slow reader may put the old value back just after we remove it. A limited cache lifetime makes sure that this ends.

### Counting clicks

Updating a counter in the database for each visit would turn a read-heavy system into a write-heavy one, and a popular link would be one very busy row.

Send events to a queue, add them up in batches and write the totals. Losing a few clicks in a crash is acceptable. **Delaying a visitor to count a click is not.**

## 6. Failures and operations

| What fails | What happens |
|---|---|
| Cache | Reads go to the replicas. Limit the load, and merge repeated reads for the same code |
| Main database | New links fail, but redirects continue |
| Click queue | Drop the events and raise an alert. Redirects continue |
| A whole region | Send visitors to another region that has a copy |

**Measure:** redirect success rate and delay, cache hit rate, and replica delay.

**Abuse is the main security problem.** Short links hide where they lead, so attackers like them.

- Allow only `http` and `https`, and check new links against lists of harmful sites.
- Check again later, because a site can become harmful after the link is made.
- [Limit](./Distributed%20Rate%20Limiter.md) how many links each user can create.
- If you fetch pages for a preview, protect against [server-side request forgery](../../security/secure-coding.md#server-side-request-forgery).

## Likely follow-ups

| Question | Answer |
|---|---|
| 100 times more data? | Split by a hash of the code. Every lookup has the code, so it goes to one place |
| Custom names? | The same table and the same insert. Block reserved words such as `login` |
| Reuse expired codes? | Avoid it. Old printed links would lead somewhere new |
| Several regions? | Random codes need little coordination, but uniqueness still must be enforced. Give each region its own first character |

## Summary to say aloud

"Writes are light, so I kept one main database. Reads are the main load, so I separated them and put a cache in front. Random codes avoid a shared counter, and the primary key catches collisions. Clicks go through a queue, so that counting never slows a visitor."

Next: [Distributed Rate Limiter](./Distributed%20Rate%20Limiter.md)
