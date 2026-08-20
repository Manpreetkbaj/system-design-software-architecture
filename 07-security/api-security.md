# API Security

## Core idea

AuthN/AuthZ, resource-level checks, rate limiting, validation, secrets, audit.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> Always check permission to the specific resource, not merely whether the caller is logged in.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
