# System Design & Backend: Know These or Get Rejected in Interviews

<!--

## Difficulty levels

| Level | Classification | Meaning |
|---|---|---|
| L1 | Foundations | Fundamental concepts and terminology |
| L2 | Core | Essential implementation and practical usage |
| L3 | Intermediate | Integration, optimization and problem-solving |
| L4 | Advanced | Distributed systems, scalability and reliability |
| L5 | Expert | Large-scale architecture and complex production engineering |

-->

## Networking & Communication

| Level | Topics |
|---|---|
| **Foundations** | DNS, TCP vs UDP, Latency, Throughput |
| **Core** | HTTP/2 & HTTP/3, WebSockets, Long Polling, Server-Sent Events, Webhooks |
| **Intermediate** | gRPC, API Versioning, Network Partitions, Clock Skew |
| **Advanced** | Connection Management, Network Timeouts, Protocol Optimization |
| **Expert** | Network Congestion Control, Service Mesh Networking, Global Traffic Routing |

## API Architecture & Management

| Level | Topics |
|---|---|
| **Foundations** | API Design Principles, REST Architecture |
| **Core** | Reverse Proxies, API Gateways, API Versioning, CORS |
| **Intermediate** | Rate Limiting, Idempotency, Request Validation, API Authentication |
| **Advanced** | API Composition, API Aggregation, Backend-for-Frontend (BFF), API Orchestration |
| **Expert** | API Governance, API Federation, Multi-Tenant API Architecture |

## Performance Engineering & Optimization

| Level | Topics |
|---|---|
| **Foundations** | Latency, Throughput, P99 Latency, Tail Latency |
| **Core** | Caching, CDN, Database Indexing, Connection Pooling |
| **Intermediate** | Cache Invalidation, Edge Caching, Query Optimization, Build Caching, N+1 Queries |
| **Advanced** | Cache Stampede, Memory Optimization, Request Batching, Performance Profiling |
| **Expert** | Workload Optimization, Capacity Planning, Performance Modeling, Bottleneck Analysis |

## Distributed Systems & Consistency

| Level | Topics |
|---|---|
| **Foundations** | CAP Theorem, Distributed Systems Fundamentals |
| **Core** | Replication, Eventual Consistency, Optimistic Locking, Pessimistic Locking |
| **Intermediate** | Distributed Locks, Leader Election, Network Partitions, Race Conditions |
| **Advanced** | Distributed Transactions, Consensus Algorithms, Quorum-Based Systems, Conflict Resolution |
| **Expert** | Paxos, Raft, Byzantine Fault Tolerance, Strong Consistency Models |

## Database Engineering

| Level | Topics |
|---|---|
| **Foundations** | Database Fundamentals, SQL vs NoSQL, Database Indexing |
| **Core** | Database Migrations, Schema Versioning, Query Optimization, N+1 Queries |
| **Intermediate** | Read Replicas, Partitioning, Connection Pooling, Replication |
| **Advanced** | Sharding, Distributed Transactions, Database Failover, Optimistic & Pessimistic Locking |
| **Expert** | Database Internals, Query Planning, Distributed Database Architecture, Consensus-Based Storage |

## Concurrency & Resource Management

| Level | Topics |
|---|---|
| **Foundations** | Threads, Processes, Memory Management |
| **Core** | Thread Safety, Garbage Collection, Memory Leaks, Race Conditions |
| **Intermediate** | Deadlocks, Connection Pooling, Backpressure, Synchronization Primitives |
| **Advanced** | Lock-Free Programming, Concurrent Data Structures, Resource Contention |
| **Expert** | Memory Model, Advanced Concurrency Control, Distributed Concurrency Management |

## Asynchronous Processing & Messaging

| Level | Topics |
|---|---|
| **Foundations** | Synchronous vs Asynchronous Processing |
| **Core** | Message Queues, Pub/Sub, Event-Driven Architecture, Cron Jobs |
| **Intermediate** | Dead Letter Queues, Retries, Exponential Backoff, Timeouts |
| **Advanced** | Saga Pattern, Distributed Transactions, Message Ordering, Event Sourcing, CQRS |
| **Expert** | Exactly-Once Processing, Stream Processing, Eventual Processing Guarantees, Distributed Workflow Orchestration |

## Resilience & Fault Tolerance

| Level | Topics |
|---|---|
| **Foundations** | Failure Handling, Health Checks |
| **Core** | Timeouts, Retries, Circuit Breakers, Rollbacks |
| **Intermediate** | Exponential Backoff, Failover, Dead Letter Queues, Liveness & Readiness Probes |
| **Advanced** | Bulkheads, Graceful Degradation, Disaster Recovery, Chaos Engineering |
| **Expert** | Fault-Tolerant Architecture, Self-Healing Systems, Multi-Region Resilience, Failure Domain Isolation |

## Scalability & Infrastructure Architecture

| Level | Topics |
|---|---|
| **Foundations** | Vertical Scaling, Horizontal Scaling |
| **Core** | Load Balancing, Reverse Proxies, Service Discovery, Autoscaling |
| **Intermediate** | Multi-Region Deployments, CDN, Edge Caching |
| **Advanced** | Global Load Balancing, Distributed Service Architecture, Capacity Planning |
| **Expert** | Geo-Distributed Systems, Active-Active Architecture, Global Traffic Engineering |

## Containerization & Orchestration

| Level | Topics |
|---|---|
| **Foundations** | Docker, Container Fundamentals |
| **Core** | Docker Images, Docker Compose, Container Networking |
| **Intermediate** | Kubernetes, Helm Charts, Liveness & Readiness Probes |
| **Advanced** | Kubernetes Scheduling, Service Mesh, Container Security, Operators |
| **Expert** | Kubernetes Internals, Custom Controllers, Multi-Cluster Orchestration |

## CI/CD & Release Engineering

| Level | Topics |
|---|---|
| **Foundations** | CI/CD Fundamentals, Build Pipelines |
| **Core** | Automated Testing, Build Caching, Semantic Versioning |
| **Intermediate** | Blue-Green Deployments, Canary Releases, Rolling Deployments, Rollbacks |
| **Advanced** | Feature Flags, GitOps, Deployment Strategies, Progressive Delivery |
| **Expert** | Release Governance, Deployment Automation at Scale, Supply Chain Security |

## Infrastructure as Code & Configuration Management

| Level | Topics |
|---|---|
| **Foundations** | Infrastructure as Code, Environment Configuration |
| **Core** | Terraform, Infrastructure Provisioning |
| **Intermediate** | Terraform Modules, State Management, Configuration Drift |
| **Advanced** | Policy as Code, Immutable Infrastructure, Multi-Environment Provisioning |
| **Expert** | Infrastructure Governance, Large-Scale Infrastructure Automation |

## Observability & Production Monitoring

| Level | Topics |
|---|---|
| **Foundations** | Logging, Monitoring, Metrics |
| **Core** | Alerting, Health Checks, Distributed Tracing |
| **Intermediate** | Observability, SLIs, SLOs, Error Budgets |
| **Advanced** | OpenTelemetry, Root Cause Analysis, Anomaly Detection |
| **Expert** | Observability Architecture, Service Reliability Analytics, Predictive Monitoring |

## Security Engineering

| Level | Topics |
|---|---|
| **Foundations** | Encryption, Authentication, Authorization |
| **Core** | IAM, OAuth, JWT Rotation, TLS, Encryption at Rest, Encryption in Transit |
| **Intermediate** | Secrets Management, WAF, DDoS Protection, CORS, CSRF |
| **Advanced** | SQL Injection, XSS, SSRF, Zero Trust Architecture, Security Auditing |
| **Expert** | Threat Modeling, Supply Chain Security, Runtime Security, Advanced Cryptographic Architecture |

## Serverless & Cloud Computing

| Level | Topics |
|---|---|
| **Foundations** | Cloud Computing Models, Serverless Fundamentals |
| **Core** | Cold Starts, Serverless Limits, Function-as-a-Service |
| **Intermediate** | Event-Driven Serverless, Serverless Scaling, Cloud Storage Integration |
| **Advanced** | Serverless Workflow Orchestration, Hybrid Cloud, Multi-Cloud Architecture |
| **Expert** | Cloud-Native Architecture, Cloud Resource Optimization at Scale |

## Reliability, Operations & Incident Management

| Level | Topics |
|---|---|
| **Foundations** | Production Incidents, Logging, Monitoring |
| **Core** | On-call, Backups, Disaster Recovery, Postmortems |
| **Intermediate** | Failover, Incident Response, Incident Classification |
| **Advanced** | Chaos Engineering, Recovery Time Objective (RTO), Recovery Point Objective (RPO) |
| **Expert** | Site Reliability Engineering (SRE), Incident Command, Reliability Governance |

## Cloud Economics & Cost Engineering

| Level | Topics |
|---|---|
| **Foundations** | Cloud Pricing Models, Resource Utilization |
| **Core** | Cost Optimization, Storage Optimization |
| **Intermediate** | Resource Right-Sizing, Autoscaling Economics |
| **Advanced** | FinOps, Cost Allocation, Workload Cost Analysis |
| **Expert** | Cloud Financial Governance, Cost-Aware Architecture |

## Additional high-value topics worth knowing

These are worth adding to your overall system design and backend engineering roadmap.

| Field | Topics |
|---|---|
| **System Design** | Monolithic Architecture, Microservices, Modular Monolith, Domain-Driven Design (DDD), Strangler Pattern |
| **API Engineering** | REST Constraints, GraphQL, OpenAPI Specification, Pagination, API Contracts |
| **Distributed Systems** | Consensus, Quorum, Vector Clocks, Split-Brain, Distributed Snapshots |
| **Database** | ACID, BASE, Database Normalization, Denormalization, MVCC, Write-Ahead Logging |
| **Messaging** | Kafka, Message Deduplication, Outbox Pattern, Inbox Pattern, Consumer Groups |
| **Performance** | Load Testing, Stress Testing, Benchmarking, Profiling |
| **Resilience** | Bulkhead Pattern, Graceful Shutdown, Graceful Degradation, Retry Storms |
| **Security** | RBAC, ABAC, OIDC, MFA, Password Hashing, SSRF Prevention |
| **Infrastructure** | VPC, Subnets, Firewalls, NAT, Reverse DNS |
| **Deployment** | GitOps, Artifact Management, Container Registries, SBOM |
| **Observability** | OpenTelemetry, Log Correlation, Trace Context Propagation |
| **Operations** | RTO, RPO, Incident Response, Root Cause Analysis |
| **Architecture** | CQRS, Event Sourcing, Hexagonal Architecture, Clean Architecture |
| **Cloud** | FinOps, Multi-Cloud, Hybrid Cloud, Cloud-Native Architecture |
