# Notification System (Kafka + Cassandra)

## Summary

An event-driven notification pipeline used for alerts, email reports, and invoice notifications. Designed for reliability, traceability, and operational support.

Note: Code and internal implementation details are proprietary; this write-up describes the architecture and key engineering decisions.

## Impact

- Processed **100,000+ notifications** across alerts, reports, and invoices
- Maintained **99.9% uptime** for critical communications
- Improved operational visibility via end-to-end delivery status tracking and failure diagnostics

## Problem

Direct, synchronous notification sending led to delays, inconsistent retry behavior, and limited auditability. The business needed a scalable system that could handle spikes, reliably deliver messages, and clearly answer: “what happened to this notification?”

## High-level flow

```mermaid
flowchart LR
  A[Upstream Services / Producers] -->|Notification event| K[(Kafka Topic)]
  K --> W[Notification Worker / Consumer]
  W --> S[(Cassandra: delivery_status)]
  W --> M[SMTP / Email Provider]
  M -->|Success/Failure| W
  W -->|Update status + error| S
  O[Ops / Support] -->|Query status| S
```

If your viewer does not support Mermaid, here’s the same flow in plain text:

Upstream Services -> Kafka Topic -> Notification Worker -> SMTP/Email Provider  
Notification Worker -> Cassandra (delivery status)  
SMTP/Email Provider -> Notification Worker (success/failure)  
Ops/Support -> Cassandra (status lookup)

## High-level architecture (described)

- Upstream services publish a notification event to a Kafka topic.
- A consumer/worker reads events from Kafka and processes them asynchronously.
- The worker writes a delivery record to Cassandra to track status (e.g., queued, processing, sent, failed).
- The worker sends the notification through the email provider (SMTP).
- On success or failure, the worker updates Cassandra with the final status and error details.
- Ops/support can query Cassandra to trace delivery status and diagnose issues quickly.

## What I owned

- Designed and implemented the producer/consumer workflow for notification events
- Built delivery status persistence to enable traceability and operational debugging
- Implemented reliability patterns such as retry handling and de-duplication to prevent duplicate sends
- Added logging/monitoring hooks to support incident triage and troubleshooting

## Reliability and failure handling

- Retries with backoff for transient failures (timeouts, provider issues)
- Idempotency / de-duplication to prevent duplicate notifications when events are reprocessed
- Status tracking and audit trails to reduce time-to-diagnosis during incidents

## Tech

Kafka • Cassandra • Kotlin/Java • SMTP • Monitoring/Logs

## What I would explain in an interview

- Why Kafka was used to decouple producers from delivery and smooth traffic spikes
- How retries were implemented safely without creating duplicate notifications
- How delivery status tracking improved incident response and reduced manual troubleshooting
