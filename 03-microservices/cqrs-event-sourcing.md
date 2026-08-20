# CQRS & Event Sourcing

## Core idea

Separate command/read models; events as state history.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> Useful selectively; both increase operational and conceptual complexity.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
