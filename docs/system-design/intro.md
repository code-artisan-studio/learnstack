---
title: System Design
sidebar_label: System Design
sidebar_position: 1
---

System design rounds test how you make decisions when there is no single right answer. This page lists the concepts to learn, then the problems to practice them on.

## Concepts

Work through the groups in order.

| # | Group | Notes |
|---|---|---|
| 1 | **Core concepts** | [Scalability](./Core%20Concepts/Scalability.md), [Capacity estimation](./Core%20Concepts/Capacity%20Estimation.md), [API design](./Core%20Concepts/API%20Design.md) |
| 2 | **Traffic and sessions** | [Load balancing](./Traffic%20and%20Sessions/Load%20Balancing.md), [Content delivery networks](./Traffic%20and%20Sessions/Content%20Delivery%20Network.md), [Service discovery](./Traffic%20and%20Sessions/Service%20Discovery.md), [Consistent hashing](./Traffic%20and%20Sessions/Consistent%20Hashing.md), [Session management](./Traffic%20and%20Sessions/Session%20Management.md) |
| 3 | **Data and caching** | [Caching](./Data%20and%20Caching/Caching%20Strategies.md), [Replication](./Data%20and%20Caching/Data%20Replication.md), [Strong consistency](./Data%20and%20Caching/Strong%20Consistency.md), [Eventual consistency](./Data%20and%20Caching/Eventual%20Consistency.md), [CAP theorem](../Data/databases/MS%20SQL/Advanced%20Concepts/CAP%20Theorem.md), [Partitioning](../Data/databases/MS%20SQL/Advanced%20Concepts/Database%20Partitioning.md), [Sharding](../Data/databases/MS%20SQL/Advanced%20Concepts/Database%20Sharding.md) |
| 4 | **Messaging** | [Pub-sub](./Messaging/Pub-Sub%20Model.md), [Message queues and delivery](./Messaging/Message%20Queues%20and%20Delivery.md), [Backpressure](./Messaging/Backpressure.md) |
| 5 | **Reliability and operations** | [Throttling](./Reliability%20and%20Operations/Throttling.md), [Load shedding](./Reliability%20and%20Operations/Load%20Shedding.md), [Observability](./Reliability%20and%20Operations/Observability.md), [Blue-green deployment](./Reliability%20and%20Operations/Blue-Green%20Deployment.md), [Multi-region and recovery](./Reliability%20and%20Operations/Multi-Region%20and%20Recovery.md) |
| 6 | **Architecture patterns** | [Microservices](./Architecture%20Patterns/microservices.md), [Event-driven](./Architecture%20Patterns/event-driven.md), [CQRS](./Architecture%20Patterns/cqrs.md), [Saga](./Architecture%20Patterns/saga.md), [Circuit breaker](./Architecture%20Patterns/circuit-breaker.md) and more |

Security applies to every group. See [Security engineering](../security/intro.md), then test yourself with the [interview questions](./Interview%20Questions.md).

## Design problems

| Problem | Main skill |
|---|---|
| **[URL shortener](./Design%20Problems/URL%20Shortener.md)** | The full method on a small problem |
| **[Distributed rate limiter](./Design%20Problems/Distributed%20Rate%20Limiter.md)** | Shared counters, accuracy and failure behavior |
| **[Notification system](./Design%20Problems/Notification%20System.md)** | Queues, retries and avoiding duplicates |
| **News feed** | Preparing results on write compared with on read |
| **Chat service** | Live connections, ordering and delivery status |
| **Metrics and monitoring** | Handling heavy writes, and storing time-based data |
| **[Security log ingestion and alerting](./Design%20Problems/Security%20Log%20Pipeline.md)** | Streaming, tenant isolation and late events |
| **[Authorization service](./Design%20Problems/Authorization%20Service.md)** | Very fast reads, caching and revoking access |
| **[Secrets storage and rotation](./Design%20Problems/Secrets%20Storage.md)** | Encryption keys, auditing and availability |
| **[AI assistant over company data](./Design%20Problems/AI%20Assistant.md)** | Search, permissions and checking model output |

## How to run a 45-minute round

1. **Requirements (5 minutes).** Agree on the main features, the scale and what matters most.
2. **Estimates (3 minutes).** Calculate only the numbers that affect a decision.
3. **API and data model (7 minutes).** Define the main calls and entities.
4. **High-level design (10 minutes).** Draw the path of one request from start to finish.
5. **Deep dives (15 minutes).** Choose the two hardest parts and compare options.
6. **Failures and operations (5 minutes).** Cover what breaks, how you would notice, and how you would release safely.

## You are ready when you can

- Give at least one alternative and its trade-off for every major choice
- Explain what happens when each component fails
- Cover security, monitoring and cost without being asked

## Further reading

- [System Design Handbook: fundamentals](https://www.systemdesignhandbook.com/guides/system-design-fundamentals/)
- [Design Gurus: interview concepts](https://www.designgurus.io/system-design-interview/concepts)
- [Design Gurus: 50 system design patterns](https://designgurus.substack.com/p/50-system-design-patterns-every-engineer)
- [Design Gurus: Grokking System Design Interview II](https://www.designgurus.io/course/grokking-system-design-interview-ii)
- [Hello Interview: system design in a hurry](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction)
- [Awesome Open Source: software architecture](https://awesomeopensource.com/categories/software-architecture)
- [17 essential design patterns](https://medium.com/@amitvsolutions/the-software-architect-deep-dive-into-17-essential-design-patterns-a0fb5a4726ab)
- [ByteByteGo: top 5 architectural patterns](https://bytebytego.com/guides/top-5-software-architectural-patterns/)
