# Capacity Estimation

## Core idea

RPS, peak factor, storage/day, bandwidth, cache sizing and event throughput.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> Requests/day = RPS × 86,400. Always estimate peak, not only average.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
