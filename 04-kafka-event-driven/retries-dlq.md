# Retries & DLQ

## Core idea

Transient vs permanent failures, retry topics, backoff, poison messages.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> A DLQ must retain enough context to diagnose and safely replay.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
