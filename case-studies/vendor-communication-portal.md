# Vendor Communication Portal (React + .NET + MySQL)

## Summary

An internal portal to streamline vendor communications and workflows, with LDAP auth, structured conversation tracking, email reply synchronization, and operational dashboards.

Note: Code and internal implementation details are proprietary; this write-up describes the architecture and key engineering decisions.

## Problem

Vendor communications were scattered across inboxes and spreadsheets, making it hard to track ownership, status, and history. Teams needed one system of record with reliable visibility and auditing.

## High-level flow

```mermaid
flowchart LR
  U[Admin User] --> UI[React Portal]
  UI --> API[.NET Core API]
  API --> DB[(MySQL)]
  API --> LDAP[(LDAP Auth)]

  CRON[Cron Poller] --> IMAP[Email Provider / Inbox]
  IMAP --> CRON
  CRON --> API
  API --> DB
```

If your viewer does not support Mermaid, here’s the same flow in plain text:

Admin User -> React Portal -> .NET Core API -> MySQL  
.NET Core API -> LDAP (authentication/authorization)  
Cron Poller <-> Email Provider/Inbox  
Cron Poller -> .NET Core API -> MySQL (persist inbound replies)

## Data model (conceptual)

- Event -> Thread/Conversation -> Message
- Supporting entities: Users/Roles, Vendors, Attachments/Documents

## What I owned

- LDAP-authenticated admin portal features and vendor workflows
- Conversation structure (Events -> Threads -> Messages) and permissions model
- Email reply synchronization via cron polling + tracking IDs
- Dashboards and unread indicators to improve operational responsiveness

## Email synchronization (key idea)

- Periodic poller checks for new replies.
- Uses tracking identifiers to map inbound emails back to the correct thread/message record.
- Updates message state and unread indicators for admin visibility and follow-up.

## Tech

React • .NET Core • MySQL • LDAP • Cron/Jobs

## What I would explain in an interview

- How tracking IDs prevented mis-threading and made sync reliable
- Tradeoffs between polling and webhooks
- How the hierarchy model improved searchability, auditing, and ownership
