# AWS Messaging

## Core idea

MSK, SQS, SNS and EventBridge patterns.

## Design questions

- What requirement makes this component/pattern necessary?
- What fails when it is unavailable?
- How does it scale?
- What consistency guarantee is required?
- How will it be observed and secured?

## Interview takeaway

> Kafka/MSK for durable streams and replay; SQS for work queues; EventBridge for routing/integration.

## Java / Spring perspective

Discuss interfaces, transactions, timeouts, retries, configuration, metrics and testability. Keep infrastructure concerns separate from domain logic.
