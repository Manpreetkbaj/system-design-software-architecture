# CAP & Consistency

## Core idea

Strong vs eventual consistency, network partitions, read-after-write, monotonic reads.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> Choose consistency per business operation rather than labeling an entire product CP or AP.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
