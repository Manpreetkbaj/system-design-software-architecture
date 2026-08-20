# Batch vs Streaming

## Core idea

Bounded vs unbounded processing, freshness, replay, checkpoints.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> Many enterprise platforms need both: batch for large periodic workloads and streaming for low-latency change.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
