# Transactions

## Core idea

ACID, isolation, optimistic locking, distributed transactions.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> Prefer local transactions and explicit distributed workflow patterns where possible.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
