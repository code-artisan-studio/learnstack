---
title: System Design Interview Questions
sidebar_label: Interview Questions
sidebar_position: 9
---

Use these to test yourself after reading a section. Answer aloud in about two minutes: define it, explain the trade-off, then say when you would use it.

## Scaling and traffic

1. What is the difference between scalability, reliability and availability?
2. How do vertical and horizontal scaling compare?
3. What are common mistakes when scaling a system, and how do you measure scalability?
4. How do Layer 4 and Layer 7 load balancing differ?
5. When would you choose least connections over round robin?
6. How do sticky sessions affect a load balancer?
7. How does consistent hashing compare with using modulo?
8. What problem do virtual nodes solve?
9. How do service discovery and load balancing work together?
10. How does a service registry work, and how does Kubernetes handle discovery?
11. What are the challenges of client-side discovery?

## Content delivery

1. What does a CDN do that DNS does not?
2. How is edge computing different from a CDN?
3. How do you deliver dynamic content quickly?
4. How can a CDN help against a denial-of-service attack?

## Caching and sessions

1. How do the main caching patterns compare?
2. How do you keep a cache up to date?
3. What is a cache stampede, and how do you prevent it?
4. What are the common eviction policies?
5. How do JSON Web Tokens and session cookies differ?
6. How do sticky sessions compare with storing sessions in Redis?
7. When and how should a session ID be rotated?

## Data and consistency

1. How does leader-follower replication work?
2. What are the trade-offs between synchronous and asynchronous replication?
3. How do partitioning and sharding differ, and how do you choose a key?
4. What does the CAP theorem say, and what does it not say?
5. How do strong and eventual consistency differ?
6. What is read-your-writes consistency, and how do you provide it?
7. How do linearizability and sequential consistency differ?
8. How do consensus algorithms provide strong consistency?

## Messaging

1. How does pub-sub compare with a message queue?
2. How do Kafka and RabbitMQ differ?
3. How do you handle a message that arrives twice?
4. When is an event better than a direct API call?
5. How do you change an event's structure without breaking consumers?

## Reliability

1. How do throttling and rate limiting differ?
2. How does a token bucket work?
3. How do you enforce a rate limit across many servers?
4. How do backpressure and load shedding differ?
5. Which requests do you drop first under heavy load, and what triggers it?
6. How does a circuit breaker differ from a retry, a timeout and a bulkhead?
7. How do you choose the failure threshold for a circuit breaker?

## Releases

1. How do blue-green, canary and rolling deployments compare?
2. How do feature flags differ from blue-green deployment?
3. How do you release a database change without downtime?

## Architecture

1. How do layered, clean, hexagonal and vertical slice architectures compare?
2. When is vertical slice architecture a poor choice?
3. How do you find the boundaries between services?
4. How do you choose an aggregate in domain-driven design?
5. When should you avoid CQRS, and how do you handle its delayed reads?
6. When is event sourcing worth the complexity, and what do snapshots do?
7. How does a saga compare with two-phase commit?
8. When would you choose orchestration over choreography?
9. How do serverless and microservices compare?
10. What causes a cold start, and how do you reduce it?
11. How does the strangler fig pattern compare with a full rewrite?
12. How do you handle a shared database during a migration?
