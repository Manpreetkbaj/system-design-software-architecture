# Scalability

## Core idea

Vertical vs horizontal scaling; stateless services; partitioning; asynchronous work; bottleneck analysis.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> At 10x traffic, identify whether CPU, network, DB writes, cache, queue lag or a hot partition becomes the constraint.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
