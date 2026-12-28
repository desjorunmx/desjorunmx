# Digital restaurant ordering platform

**Domain:** Restaurant commerce · **Status:** Evolving business application

## Problem

A restaurant needs ordering workflows that connect the customer experience with administration and operations, while keeping price calculations and external service events reliable.

## Solution

A full-stack ordering application with a digital menu, cart, order administration, server-side price calculation and integration workflows for payments and point-of-sale operations.

```mermaid
flowchart LR
  A[Menu and cart] --> B[Order API]
  B --> C[Relational database]
  C --> D[Order administration]
  E[Payment events] --> B
  D --> F[POS and print workflow]
```

## Technical decisions

- Server-side price calculation rather than trusting the customer-facing cart.
- Order and customer state represented in a relational data model.
- Payment-event verification and retry-aware handling.
- Separation of ordering, administration and external integration boundaries.

**Technologies used:** Next.js, React, TypeScript, PostgreSQL, Prisma, REST APIs, webhooks, Vercel.

## Quality and boundaries

Selected automated tests check pricing and payment-event handling using test inputs. This summary does not claim that every external integration or live payment was verified for this portfolio.

## My contribution

I worked on the digital ordering experience, operational requirements, integration design, testing, and ongoing iteration of the application using an AI-assisted development workflow.

Proprietary code, live credentials, financial data and customer information are not included in this public case study.
