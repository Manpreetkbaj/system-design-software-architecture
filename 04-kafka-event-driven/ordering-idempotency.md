# Ordering & Idempotency

## Core idea

Business keys, duplicate delivery, idempotency tables/keys.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> At-least-once transport plus idempotent business processing is a common practical design.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
