# Change Data Capture

## Core idea

Transaction-log capture, Debezium-style flow, incremental synchronization.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> CDC reduces source load and improves freshness compared with repeated full extracts.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
