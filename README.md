# Baikal Online School

**A production operations platform for a small online school: inquiries, enrollment, scheduling, attendance, lesson balances, and online payments in one Next.js and PostgreSQL application.**

**Vladimir Ulandaev** · Full-Stack Developer | Product Engineer · Denver, Colorado, United States

[GitHub](https://github.com/vulandaev) · [LinkedIn](https://www.linkedin.com/in/vladimir-ulandaev/) · [Live platform](https://baikalstudy.ru)

> **Status:** Live in production at one online school, with separate administrator and teacher workspaces. During production acceptance, a real payment produced the expected lesson credit and an automatic tax receipt.

- **My role:** Product author and AI-assisted full-stack developer. I defined the requirements and business rules, shaped the architecture together with AI tools, organized testing, and controlled releases and production acceptance.
- **Stack:** JavaScript · Next.js 15 (App Router) · React 19 · Node.js 22 · PostgreSQL 18 · SQL and PL/pgSQL · CSS
- **Integrations:** Robokassa hosted checkout (a Russian payment gateway) with provider-generated tax receipts
- **Scope:** 24 pages · 44 HTTP handlers in 40 API route modules · 15 database tables · 41 top-level test scripts
- **Tests:** 987/987 offline regression tests in one release; 213/213 targeted offline tests and 35/35 PostgreSQL integration test groups in another (results are per release, not cumulative)

This repository is a written case study. The application source code and operational data are private.

## The problem

A small online school handled inquiries, enrollment, scheduling, payment requests, and payment tracking across separate manual tools. That made it easy to create duplicate requests, lose track of enrolled students, make scheduling mistakes, and interpret the same money in two different ways.

Baikal Online School brings those workflows into one system while keeping four things strictly separate: lesson units, confirmed payments, delivered services, and the allocation of payments to services.

## What the product does

- Public site in Russian and English with recoverable submissions and duplicate protection for the same inquiry operation.
- Administrator workspace and a permission-scoped teacher workspace.
- Atomic student registration: the student and the first enrollment are created together or not at all.
- Individual and group lessons, saved attendance, and lesson-unit balances.
- Scheduling in the school's time zone with a 24-hour date and time picker.
- Server-priced payment requests, signed payment notifications, and tax receipt line items.
- Separate tracking of payments received, delivered services, expenses, advances, and allocations.

## Product screenshots

Selected views from the public site and isolated local QA. Staff records, lesson balances, and future lesson dates are synthetic; mobile views were captured with an emulated viewport.

Internal staff workflows are currently localized for the operating school team. Some screens are shown in Russian to demonstrate enrollment controls, teaching assignments, scheduling, and balance review; all walkthrough captions are in English.

### Public programs and pricing

![English landing-page pricing section with individual and group lesson options](screenshots/product/public-landing-pricing.png)

The landing page explains the available programs and lesson formats before a visitor starts an inquiry. These are public catalog prices, not school revenue or customer transactions.

### 24-hour school-time scheduling

![Open calendar beside 24-hour lesson scheduling controls in the teacher workspace](screenshots/product/lesson-scheduling.png)

A shared calendar and separate hour/minute selectors make school time explicit. Teachers can review scheduled lesson counts and balance warnings alongside the lesson form.

<details>
<summary>Explore enrollment, attendance, intake, and mobile views</summary>

### Admin enrollment management

![Administrator enrollment table with teaching assignments, status controls, and synthetic balances](screenshots/product/admin-enrollment-management.png)

Administrators manage teaching assignments and enrollment status beside scheduling controls. Intentionally long synthetic names also show how the table handles wrapping.

### Teacher workspace

![Teacher view of assigned individual and group enrollments with lesson planning controls](screenshots/product/teacher-workspace.png)

Teachers work with their assigned individual and group enrollments. The view keeps lesson balances, scheduled counts, and planning controls together.

### Consultation intake

![English consultation form showing program, preferred lesson format, comments, and consent](screenshots/product/consultation-intake.png)

This selected section of the public form collects program and format preferences, comments, and consent. Contact fields and customer submissions are not shown.

### Attendance and balance review

![Group attendance review with synthetic participants and a balance warning before completion](screenshots/product/attendance-balance-review.png)

Staff review each participant's attendance and the lesson-unit impact before completion. A warning highlights insufficient lesson credit without changing the existing completion rules.

### Responsive enrollment cards

<img src="screenshots/product/mobile-enrollment.png" alt="Mobile enrollment card with status, synthetic lesson balance, warning, and scheduling controls" width="390">

On a mobile-sized viewport, enrollment information becomes a readable card with the same status, balance, and scheduling controls. This is a browser viewport capture, not a claim of physical-device QA.

</details>

For payment requests, callbacks, and the financial ledger, see the [payment integration case study](PAYMENT-INTEGRATION.md).

## Engineering highlights

- **Idempotent payment callbacks.** Valid notifications post invoice confirmation, lesson credit, and the accounting record in one PostgreSQL transaction. A matching retry verifies the saved result without another credit; a concurrent request may receive HTTP 503 while the transaction gate is busy.
- **Concurrency-safe lesson completion.** Ordered row locks, advisory locks, and unique constraints keep two completions from debiting the same lesson/enrollment pair twice or consuming the same paid lesson unit. Lesson status, attendance, debit, and financial records commit or roll back together.
- **Immutable pricing.** Each invoice freezes its price basis, quantity, and total at creation. Application arithmetic uses integer minor units, so totals reconcile exactly, and catalog changes never rewrite an existing invoice.
- **Atomic registration.** The student record, enrollment, inquiry update, and activity history are written in a single transaction.
- **Recoverable submissions.** A client-side operation ID lets a retry after a lost response recover the original inquiry, without persisting personal form data. Recovery depends on keeping that ID in browser storage; legitimate new inquiries remain allowed.
- **Controlled releases.** Each release ships from an isolated candidate with an approved file list. Rollback is a reviewed revert that leaves live data untouched.

Each highlight is covered in the [engineering case studies](ENGINEERING-CHALLENGES.md).

## How I built it

I built Baikal Online School with AI-assisted development as my working method, from the first version to production.

- **Initially:** I worked with ChatGPT and assembled the application in Visual Studio Code. I manually created files for the generated JavaScript pages and components, integrated them, ran the app, checked the results, and drove the fixes.
- **Since then:** I've worked mainly with AI coding agents, primarily OpenAI Codex, along with Claude Code and Google Antigravity. I use ChatGPT, Claude, and Google Gemini for analysis and reviews.

AI tools generated substantial portions of the implementation and supported syntax checks and much of the code-level review. I remained accountable for integration and release outcomes; this does not imply that I manually wrote all the code or reviewed every line. My part of the work:

- Initiating the product and defining its concept, functional requirements, and business rules.
- Architecture and data-model decisions, designed together with AI tools.
- Evaluating proposed technical solutions against the school's actual needs.
- Finding functional, logic, and UX defects, and turning real-world use into new requirements.
- Organizing automated and manual testing, and requesting independent technical reviews and re-reviews.
- Coordinating several AI coding assistants on one codebase.
- Release control and production acceptance, including real payments, lesson crediting, and automatic tax receipts.

**Tools:** Visual Studio Code · OpenAI Codex · Claude Code · Google Antigravity · ChatGPT · Claude · Google Gemini · Git and GitHub · PowerShell

## Architecture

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

One Next.js deployment with domain modules and explicit PostgreSQL transactions, not microservices. See [Architecture](ARCHITECTURE.md) for details.

## Testing

Results are recorded per release. Test sets overlap between releases, so the numbers are not cumulative.

| Release | Result |
|---|---|
| Balance and responsive UI (`e731d1a`) | 987/987 offline regression tests |
| Payment receipts (`076d05f`, production release) | 213/213 targeted offline tests · 35/35 PostgreSQL integration test groups |

A *PostgreSQL integration group* is a scenario run against a real PostgreSQL database with several assertions. Browser groups are a separate measure. Releases also went through release-specific browser QA, a production build check, and production acceptance. See [Testing](TESTING.md) for all releases and known limitations.

## Documentation

| Document | Focus |
|---|---|
| [Architecture](ARCHITECTURE.md) | Application boundaries and technical choices |
| [Database](DATABASE.md) | Data model, lesson lifecycle, and integrity mechanisms |
| [Payment integration](PAYMENT-INTEGRATION.md) | Pricing, callbacks, accounting, and tax receipts |
| [Engineering case studies](ENGINEERING-CHALLENGES.md) | Eight problems, their solutions, and trade-offs |
| [Testing](TESTING.md) | Release results, metrics, and known limitations |
| [Deployment](DEPLOYMENT.md) | Release workflow, rollback, and backup validation |
| [Security](SECURITY.md) | Safeguards and responsible reporting |
| [Roadmap](ROADMAP.md) | Delivered scope and future work |

## Scope

This is a single-school MVP. A student and parent portal, offline mode, and multi-school operation are not implemented, and the system has not been load-tested at large scale.
