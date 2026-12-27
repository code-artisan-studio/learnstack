---
title: API Design
sidebar_label: API Design
sidebar_position: 3
---

An API is a promise to its callers. Good design makes the correct use obvious, makes retries safe, and leaves room to change later.

## Choosing a style

| Style | Good for | Watch out for |
|---|---|---|
| **REST** | Public APIs, simple resources, HTTP caching | Several calls to build one screen |
| **gRPC** | Fast calls between internal services, streaming | Limited direct support in browsers |
| **GraphQL** | Many clients that need different fields | Expensive queries, and harder caching |
| **Webhooks** | Telling other systems about events | Retries, and proving who sent the call |

In an interview, REST for outside callers and gRPC between services is a reasonable default. Explain why it fits your case.

## Resources and status codes

Use nouns for resources and HTTP methods for actions:

```text
POST   /v1/documents              create
GET    /v1/documents/{id}         read
GET    /v1/documents?limit=50     list
PATCH  /v1/documents/{id}         change some fields
DELETE /v1/documents/{id}         delete
```

| Code | Meaning | Should the caller retry? |
|---|---|---|
| 400 | The request is invalid | No |
| 401 | The caller is not signed in | After signing in |
| 403 | Signed in, but not allowed | No |
| 404 | Not found, or hidden from this caller | No |
| 409 | Conflicts with the current state | After reading the latest version |
| 429 | Too many requests | Yes, after a delay |
| 500, 503 | The server failed or is busy | Yes, if the action is safe to repeat |

Return 404 instead of 403 when even confirming that an item exists would leak information.

## Safe retries with idempotency

A client sends a payment and the connection drops. Did it go through? The client cannot tell, so it must be able to try again without paying twice.

An operation is **idempotent** when doing it several times has the same effect as doing it once. By definition in HTTP, `GET`, `PUT` and `DELETE` are idempotent. `POST` is not, so add an **idempotency key**:

1. The client creates a unique key for the action and sends it with every attempt.
2. The server saves the key **in the same transaction** as the change, using a unique constraint.
3. If the key already exists, the server returns the saved result and does nothing else.

Three details interviewers ask about:

- **Two attempts at the same time:** the unique constraint lets only one succeed.
- **The same key with different content:** reject it, because it is a client bug.
- **How long to keep keys:** longer than clients keep retrying, such as 24 hours.

## Retrying well

- Retry only failures that may be temporary, such as 429, 503 and timeouts.
- Wait longer after each attempt. This is called **exponential backoff**.
- Add a random delay, called **jitter**, so that clients do not all return at once.
- Limit the number of attempts, and set a deadline for the whole operation.
- Retry at one layer only. Three layers that each make 3 attempts can turn one request into 27.
- Combine retries with a [circuit breaker](/docs/system-design/Architecture%20Patterns/circuit-breaker) so that a failing service gets time to recover.

## Pagination

| Method | How it works | Strength | Weakness |
|---|---|---|---|
| **Offset** | `offset=1000&limit=50` | Can jump to any page | Slow on deep pages, and rows shift when data changes |
| **Cursor** | "Give me 50 items after this one" | Fast and stable at any depth | Cannot jump to page 20 |

Use cursors for large or changing lists. Sort by a unique value, or add the ID as a tie-breaker, so that no row is skipped. Always enforce a maximum page size.

## Changing an API safely

- **Usually safe:** adding an optional field, or a new endpoint.
- **Breaking:** removing or renaming a field, changing its type, or making an optional input required.

For breaking changes, publish a new version, run both, measure who still uses the old one, and announce an end date.

## Long-running work

Do not hold a connection open for minutes. Return **202 Accepted** with a link to check:

```text
POST /v1/exports        -> 202 Accepted, Location: /v1/exports/42
GET  /v1/exports/42     -> { "status": "running" }
GET  /v1/exports/42     -> { "status": "done", "downloadUrl": "..." }
```

## Security checklist

- Check permissions on **every object**, not only at sign-in. Changing the ID in a URL must not expose another user's data.
- Take the tenant from the verified token, never from the request body.
- Validate the size, type and range of every input.
- Return only the fields the caller needs.
- Apply [rate limits](/docs/system-design/Throttling) per caller.
- Keep secrets and personal data out of URLs, because URLs end up in logs.

## Interview answer (30 seconds)

"I will expose REST endpoints for documents, with cursor pagination on lists. Creating a document accepts an idempotency key, so clients can safely retry after a timeout. The tenant comes from the token, and each request checks access to that specific document. Exports take minutes, so they return 202 with a status link."

## Likely follow-ups

- How do you stop a retry from charging a customer twice?
- When would you choose gRPC over REST?
- How do you remove a field that hundreds of clients may use?
- How do you keep one customer from using all the capacity?
