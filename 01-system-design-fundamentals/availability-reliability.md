# Availability & Reliability

## Core idea

Redundancy, health checks, failover, multi-AZ, graceful degradation, RTO/RPO.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> Availability is not the same as durability. Design failure domains explicitly.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
