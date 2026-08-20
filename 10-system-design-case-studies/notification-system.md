# Notification System

## Requirements

Define functional requirements, latency, availability, consistency, retention, security and expected scale.

## High-level architecture

```text
Producer → notification orchestrator → per-channel queues → email/SMS/push workers → provider adapters.
```

## Deep-dive checklist

- API/event contracts
- data model and indexes
- partitioning and ordering
- cache strategy
- retries, DLQ and idempotency
- failure modes and degradation
- security and privacy
- metrics, logs, traces and SLOs
- multi-AZ / disaster recovery
- 10x scale bottleneck

## Interview close

Explain the main trade-off you chose, the consistency boundary, the likely bottleneck and the next production enhancement.
