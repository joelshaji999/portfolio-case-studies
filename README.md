# Portfolio Case Studies (Architecture + Impact)

This repo contains architecture-focused write-ups of production systems I built or contributed to (code is proprietary, so these are structured case studies with diagrams, design decisions, and outcomes).

**Portfolio site:** https://joel-shaji-portfolio.vercel.app/

## Highlights

- **Backend + distributed systems:** event-driven processing, retries, idempotency, data modeling, operational reliability.
- **Full-stack delivery (when needed):** internal tools/portals, auth, workflows, dashboards.

---

## Case Studies

### 1) Notification System (Kafka + Cassandra)

- **Impact:** 100,000+ notifications processed, 99.9% uptime
- **Focus:** event-driven design, retries/backoff, de-duplication, delivery traceability
- **Read:** [case-studies/notification-system.md](case-studies/notification-system.md)

### 2) Vendor Communication Portal (React + .NET + MySQL)

- **Focus:** LDAP auth, event/thread/message hierarchy, email reply sync, dashboards/unread indicators
- **Read:** [case-studies/vendor-communication-portal.md](case-studies/vendor-communication-portal.md)

### 3) Reports & Invoice Pipeline (Spring Boot + Postgres + POI)

- **Focus:** on-demand Excel exports, daily scheduled invoices, data consistency, failure handling
- **Read:** [case-studies/reports-invoice-pipeline.md](case-studies/reports-invoice-pipeline.md)

---

## Confidentiality Note

These documents intentionally avoid proprietary identifiers (company names, customer data, internal URLs, exact schemas, secrets). I’m happy to discuss deeper implementation details in interviews.
