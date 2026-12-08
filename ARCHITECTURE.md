# Architecture

[Back to the case study](README.md)

## Product boundary

Baikal Online School is an operational application for one school. It combines a public website with authenticated administrator and teacher workspaces. A student record is an operational entity, not a student login account.

This document describes production release `076d05f` (December 2026).

## System context and application structure

```mermaid
flowchart TB
    Staff["School staff"]
    Buyer["Student or parent"]
    subgraph APP["Single Next.js application"]
        Public["Public RU/EN pages"]
        StaffPages["Staff pages (Server Components)"]
        Forms["Staff forms (Client Components)"]
        API["HTTP route handlers"]
        Domain["Domain modules"]
        Pool["PostgreSQL connection pool"]
        Public --> API
        StaffPages --> Forms
        Forms --> API
        StaffPages -->|"Server-side reads"| Pool
        API --> Domain
        Domain --> Pool
    end
    DB[("Managed PostgreSQL")]
    Provider["Robokassa hosted checkout"]
    Fiscal["Provider-generated tax receipts"]
    Mirror["Optional inquiry mirror"]
    Staff --> StaffPages
    Staff -.->|"Shares payment link"| Buyer
    Buyer --> Public
    Buyer -->|"Pays"| Provider
    Provider -->|"Signed payment notification"| API
    Provider --> Fiscal
    API --> Mirror
    Pool --> DB
```

[Mermaid source](diagrams/system-architecture.mmd)

The boxes inside the application are logical responsibilities within **one deployment**, not independent services.

### Presentation

- Next.js App Router pages provide public content and staff views.
- Server Components read authenticated operational data on the server.
- Client Components handle forms, scheduling controls, pending states, and retry recovery.
- Shared components cover navigation, responsive tables, date and time selection, and lesson-balance information.

### HTTP and domain logic

Route Handlers expose the application's HTTP operations. Domain modules implement authorization, inquiry processing, enrollment, scheduling, the lesson lifecycle, pricing, payment requests, and financial posting.

The layering is pragmatic rather than strict clean architecture: some database reads and workflow logic still live in pages and route handlers.

### Persistence

The application uses `pg.Pool` from node-postgres, parameterized SQL, and explicit transactions. Database constraints and triggers back up application-level rules. Critical workflows re-check the actor, session, ownership, and current state while holding the appropriate locks.

Server Components can read through the pool directly; not every server-rendered read goes through the application's own HTTP API.

### External boundaries

- Robokassa, a Russian payment gateway, hosts checkout and sends signed payment notifications.
- The payment provider generates tax receipts from line items the application sends.
- An optional inquiry mirror receives new inquiries on a best-effort basis after the primary database write.
- The source code lives in a private GitHub repository, and Timeweb Cloud App Platform builds and hosts the application.

The application doesn't integrate directly with a tax authority, and it doesn't send payment links by email.

## Stack

| Area | Technology |
|---|---|
| Framework | Next.js 15 (App Router) |
| UI | React 19 |
| Runtime | Node.js 22 |
| Database | PostgreSQL 18 (managed) |
| Database access | node-postgres (`pg`) with a connection pool |
| Password hashing | bcrypt (bcryptjs) |
| Styling | Plain CSS with Grid, Flexbox, media queries, and container queries |
| Languages | JavaScript, SQL, and PL/pgSQL |

The stack doesn't include TypeScript, an ORM, Redis, or microservices.

## Public rendering and language

Public pages are available in Russian and English. Middleware reads the language cookie and supplies server-side request metadata; the root layout renders the matching document language and metadata. Request-dependent server rendering avoids sharing the application's full-route HTML cache across language choices.

Client-side language state is reconciled with the server. English versions of legal pages are labeled as reference translations. Staff workflows are primarily in Russian.

## Scheduling design

Staff enter school wall-clock times. The server interprets them in the school's time zone (`Asia/Irkutsk`), and PostgreSQL determines the stored absolute instant.

A shared 24-hour picker controls the selection. It uses a calendar portal, explicit hour and minute options, a school time-zone label, and an end-time preview, so it never depends on an operating system's AM/PM interpretation.

## Financial boundaries

The model keeps five concepts separate:

1. A payment request (invoice).
2. Confirmed money received.
3. Lesson-unit credits and debits.
4. The historical value of a delivered service.
5. The allocation of a paid lesson unit to a service charge.

Keeping them separate prevents the same money from being counted twice. See [Database](DATABASE.md) and [Payment integration](PAYMENT-INTEGRATION.md).

## Trade-offs

- **Monolith.** One deployment keeps releases and transactional coordination manageable at the school's current scale.
- **Explicit SQL instead of an ORM.** It gives direct control over locks and financial invariants, at the cost of more domain-specific persistence code.
- **Best-effort inquiry mirror.** The mirror is not a durable integration queue.
- **No offline mode.** PWA metadata supports an installable public presentation, but there is no service-worker-based offline operation.
- **No large-scale load testing.** Behavior beyond the school's current usage has not been measured.

## Related diagrams

- [Database ERD](DATABASE.md#conceptual-erd)
- [Lesson lifecycle](DATABASE.md#lesson-lifecycle)
- [Registration transaction](ENGINEERING-CHALLENGES.md#1-atomic-student-registration-and-initial-enrollment)
- [Payment processing](PAYMENT-INTEGRATION.md#processing-sequence)
- [Release workflow and rollback](DEPLOYMENT.md#release-workflow)
