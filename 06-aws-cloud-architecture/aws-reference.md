# AWS Reference Architecture

## Core idea

Route 53 → CloudFront → API Gateway/ALB → EKS/ECS/Lambda → data/messaging services.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> Map each cloud service to a capability; avoid naming services without explaining why.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
