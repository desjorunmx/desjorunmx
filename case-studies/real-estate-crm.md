# Real estate CRM and website

**Domain:** Real estate operations · **Status:** Evolving business application

## Problem

Commercial teams need a consistent way to capture prospects, quote inventory, coordinate reservations and track visits without relying on disconnected spreadsheets or manual handoffs.

## Solution

A CRM paired with a public-facing website. The application models leads, available inventory, quotations, reservations, payment reports, and appointment workflows.

```mermaid
flowchart LR
  A[Public website] --> B[Lead intake API]
  B --> C[CRM]
  C --> D[Relational database]
  C --> E[Calendar integration]
  C --> F[Inventory and quote workflow]
```

## Technical decisions

- Relational data model for prospects, inventory and commercial records.
- Transaction-aware reservation workflows to reduce conflicting changes.
- Server-side validation of quote inputs and payment schedules.
- Integration boundaries for public lead capture and calendar synchronization.
- Separation of user-facing operations, API logic and persistence.

**Technologies used:** JavaScript/TypeScript, Node.js, PostgreSQL, Prisma, Vercel, REST APIs, Google Calendar.

## Quality and boundaries

Selected automated tests cover commercial workflows and validation. This case study describes application scope, not a certification of production availability. Payment recording is not equivalent to an active payment processor. Integration behavior and security require ongoing verification.

## My contribution

I worked on translating business requirements into application workflows, iterating on the CRM and website integration, coordinating development with AI-assisted tooling, and validating the software through testing and deployment workflows.

This public case study is anonymized. Proprietary source code, client identifiers, real records and environment configuration are not included.
