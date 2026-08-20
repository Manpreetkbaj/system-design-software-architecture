# Resiliency Patterns

## Core idea

Timeouts, bounded retries, jitter, circuit breakers, bulkheads, load shedding.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> Retries without idempotency can turn a transient failure into duplicate business actions.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
