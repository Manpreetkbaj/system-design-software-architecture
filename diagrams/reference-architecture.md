# Reference Architecture Diagram

```mermaid
flowchart LR
  U[Client] --> DNS[DNS]
  DNS --> CDN[CDN / Edge]
  CDN --> GW[API Gateway]
  GW --> LB[Load Balancer]
  LB --> S[Java / Spring Services]
  S --> R[(Redis)]
  S --> DB[(PostgreSQL)]
  S --> K[Kafka]
  K --> W[Workers]
  W --> O[(Object Storage)]
  K --> A[Analytics / Snowflake]
  S --> OBS[Metrics / Logs / Traces]
```
