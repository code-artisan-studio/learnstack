---
title: Security Principles and Threat Modeling
sidebar_label: Principles and Threat Modeling
sidebar_position: 2
---

Threat modeling means looking at a design and asking how it could be attacked, **before** it is built. It gives you a repeatable way to add security to any design discussion, instead of a list of random worries.

## The principles

| Principle | Meaning | Example |
|---|---|---|
| **Least privilege** | Give only the access that is needed, for only as long as needed | A reporting service can read one table and write nothing |
| **Default deny** | Anything not clearly allowed is refused | A new endpoint requires sign-in unless marked public |
| **Defense in depth** | Several layers, so that one failure is not enough | Input checks, limited database rights **and** alerts |
| **Zero Trust** | Being on the internal network proves nothing | Every service call is authenticated and authorized |
| **Assume breach** | Plan for an attacker who is already inside | Separate networks, short-lived credentials, good logs |
| **Fail securely** | An error must not open the door | If the permission check times out, refuse |
| **Keep it simple** | Fewer parts mean fewer mistakes | One shared authorization library, not ten copies |

**Blast radius** is a useful phrase: how much damage is possible if this one part is taken over? Many of these principles exist to make it smaller.

## The four questions

1. **What are we building?** Draw the parts and how data moves between them.
2. **What can go wrong?** Look for threats at each step.
3. **What will we do about it?** Choose a defense, or accept the risk openly.
4. **Did we do a good job?** Test the defenses, and repeat when the design changes.

## Trust boundaries

A **trust boundary** is a place where data moves between parts that trust each other differently. Most threats appear there.

Common boundaries:

- From the internet to your service
- From your service to a partner's service
- Between two tenants
- From a normal user to an administrator
- From **stored** user content to the code that later reads it

The last one is easy to forget. Data does not become safe because it is in your own database.

## STRIDE

STRIDE is a checklist for question 2. Go through it at each trust boundary.

| Letter | Threat | Question to ask | Usual defense |
|---|---|---|---|
| **S** | Spoofing | Can someone pretend to be another user or service? | [Authentication](./authentication.md) |
| **T** | Tampering | Can data be changed on the way or in storage? | [Signatures, TLS](./cryptography.md), limited write access |
| **R** | Repudiation | Can someone deny what they did? | Audit logs |
| **I** | Information disclosure | Can someone read what they should not? | [Authorization](./authorization.md), encryption |
| **D** | Denial of service | Can someone make it unavailable? | [Limits](../low-level-design/rate-limiter.md), size caps, timeouts |
| **E** | Elevation of privilege | Can someone gain more rights? | Least privilege, checks on the server |

## Worked example: file upload service

**The system:** a user uploads a document. A background worker scans it and creates a preview. Other people in the same tenant can download it.

### 1. Draw it

```text
Browser ==(A)==> Upload API ----> Object storage
                     |                  |
                     v                (B)
                   Queue --------> Preview worker
                                        |
Browser <==(C)== Download API <---------+
```

The trust boundaries are:

- **A:** untrusted users send data in.
- **B:** the worker opens files that an attacker may have made.
- **C:** content from one user goes to another.

### 2 and 3. Find threats and choose defenses

| Boundary | Threat | Defense |
|---|---|---|
| A | **D:** huge files, or thousands of them | Size limit, per-user quota, rate limit |
| A | **T:** a file name such as `../../app.config` | Generate our own storage name. Keep the original only as text |
| A | **S:** uploading as another user | Take the user and tenant from the verified session, never from the request body |
| B | **E:** a file that attacks the preview library | Run the worker in a sandbox with no network and few rights. Keep the library updated |
| B | **D:** a small file that expands to a huge one | Limits on memory, time and output size |
| C | **I:** guessing another tenant's file ID | Check permission on **every** download |
| C | **T:** an HTML file that runs a script on our site | Serve files from a separate domain, as downloads |
| All | **R:** "I never shared that file" | Record uploads, shares and downloads |

### Set priorities

You cannot fix everything at once. Compare how **likely** each threat is with how much **harm** it causes. Here I would start with:

1. **Permission on every download**, because it is easy to attack and exposes customer data.
2. **The sandbox for the worker**, because taking it over could expose every tenant.
3. **Size and rate limits**, because they are cheap to add.

### 4. Check it

- An automated test where tenant A asks for tenant B's file and must be refused
- A test that uploads an oversized file and a file that expands
- An alert when one user downloads far more than usual

## What to do with each risk

| Choice | Example |
|---|---|
| **Remove** | Drop the feature that needs the risky access |
| **Reduce** | Add a check, a limit or isolation |
| **Transfer** | Use a managed sign-in service |
| **Accept** | Write down who accepted it, why, and when to look again |

## Worked question: a stolen credential

**How would you limit the damage from a stolen service credential?**

- **Before:** give it few rights, make it expire in minutes or hours, and allow it only from expected places. Best of all, use a [managed identity](./secrets-and-identity.md), so that there is no stored secret to steal.
- **During:** alert on unusual use, such as a new location, a new API or a sudden increase in reads.
- **After:** revoke it, replace it, and use audit logs to learn what was accessed.

The "before, during, after" structure works for almost any security question.

## Common mistakes

- **Listing attacks without a diagram.** You will miss whole parts of the system.
- **Saying "we use HTTPS" and stopping.** It protects data on the way, and nothing else.
- **Trusting internal calls** because they come from inside.
- **Naming threats without a priority or an owner.**
- **Doing it once.** A new feature can add a new boundary.

## What to say in an interview

1. "Let me mark the trust boundaries on this diagram first."
2. "The most serious threat here is one tenant reading another's data, so I will start there."
3. "If this worker is taken over, it can reach only one queue and one folder."
4. "I would accept this risk for the first version, because it needs administrator access and we would see it in the logs."

## Practice

Spend 20 minutes on each. Draw it, mark the boundaries, and list the five most important threats.

- A password reset flow
- A webhook receiver for payments
- An internal admin tool that can view customer accounts
- A chat assistant that can search company documents

Next: [Authentication](./authentication.md)
