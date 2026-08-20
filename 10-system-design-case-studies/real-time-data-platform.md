# Real Time Data Platform

## Requirements

Define functional requirements, latency, availability, consistency, retention, security and expected scale.

## High-level architecture

```text
Sources → Kafka/CDC → stream processing → operational store + object storage → Snowflake.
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
