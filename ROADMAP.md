# Product Scope and Roadmap

[Back to the case study](README.md)

This page separates what is delivered from known boundaries and possible future work. It is not a delivery commitment.

## Delivered scope

| Area | Delivered |
|---|---|
| Public site | RU/EN content, inquiry workflow, legal reference pages, responsive layout |
| Staff operations | Administrator and permission-scoped teacher workspaces |
| Intake | Atomic student registration with first enrollment; linking of existing students |
| Lessons | Individual and group scheduling, attendance, completion, cancellation, and rescheduling |
| Time and UI | School time-zone handling, 24-hour picker, responsive operational tables |
| Balances | Lesson-unit ledger and informational planning coverage |
| Payments | Server-priced requests, frozen terms, signed callback processing |
| Tax receipts | Provider line items, verified with a real single-lesson payment |
| Finance | Confirmed payments, expenses, service charges, advances, and supported allocations |
| Release process | Isolated QA, approved release artifacts, controlled publication, backup validation |

## Delivered with boundaries

- Installable PWA presentation, without offline workflows.
- Public RU/EN localization, with staff workflows primarily in Russian.
- A domain-specific allocator, without general partial coverage, automatic repricing, or refunds.
- Logical restore validation, without a full infrastructure disaster-recovery exercise.

## Engineering priorities

| Direction | Purpose |
|---|---|
| Test automation and CI | Make the regression suite easy to run consistently, including in CI |
| Observability | Better event timing, release correlation, and safe diagnostics |
| Physical-device testing | Extend browser coverage beyond viewport and touch emulation |
| Recovery preparation | Exercise more of the configuration, role, and infrastructure recovery path |
| Provider reconciliation | Evaluate provider fee and settlement records without duplicating expense entries |
| Financial extensions | Review internal adjustments and broader allocation needs as separate releases |
| Documentation | Keep release claims and documentation aligned |

A deferred internal-adjustment database migration is not part of the production release or the ten published migration files. It needs its own review, validation, and approval.

The real single-lesson tax receipt does not establish the tax treatment of package prepayments. Multi-lesson preview checks confirmed itemization only; any expanded commercial prepayment scenario needs a separate decision and tax confirmation.

## Product options requiring a separate decision

- Student or parent accounts.
- Homework, learning materials, and other LMS features.
- Additional notification channels.
- Broader financial adjustment and refund workflows.
- Multi-school operation.
- New commercial prepayment models.

None of these is implemented.
