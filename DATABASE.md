# Database and Transactional Integrity

[Back to the case study](README.md)

## Model

The production schema has **15 PostgreSQL tables defined in 10 SQL migration files**. The diagram below uses conceptual names and deliberately omits personal fields, operational values, and full DDL. Attribute types in the diagram are conceptual.

## Conceptual ERD

```mermaid
erDiagram
    STAFF_USER ||--o{ STAFF_SESSION : authenticates
    STAFF_USER ||--o{ LEAD_ACTIVITY : records
    LEAD ||--o{ LEAD_ACTIVITY : has_history
    STUDENT |o--o{ LEAD : may_be_linked
    STUDENT ||--o{ ENROLLMENT : has
    STAFF_USER |o--o{ STUDY_GROUP : teaches
    STAFF_USER |o--o{ ENROLLMENT : individual_assignment
    STUDY_GROUP |o--o{ ENROLLMENT : group_membership
    ENROLLMENT |o--o{ LESSON : individual_target
    STUDY_GROUP |o--o{ LESSON : group_target
    LESSON ||--o{ ATTENDANCE : has_saved_roster
    ENROLLMENT ||--o{ ATTENDANCE : participates
    ENROLLMENT ||--o{ BALANCE_ENTRY : has_units
    LESSON |o--o{ BALANCE_ENTRY : may_debit
    ENROLLMENT ||--o{ PAYMENT_REQUEST : has_invoices
    PAYMENT_REQUEST |o--o| BALANCE_ENTRY : may_credit
    PAYMENT_REQUEST ||--o| PAYMENT_RECEIPT : may_confirm
    BALANCE_ENTRY ||--o| PAYMENT_RECEIPT : credit_reference
    LESSON ||--o{ SERVICE_CHARGE : may_be_valued
    ATTENDANCE ||--o| SERVICE_CHARGE : attendance_reference
    BALANCE_ENTRY ||--o| SERVICE_CHARGE : debit_reference
    PAYMENT_RECEIPT ||--o{ ALLOCATION : supplies_units
    SERVICE_CHARGE ||--o| ALLOCATION : may_be_covered
    STAFF_USER ||--o{ EXPENSE : records

    STAFF_USER {
        string role
    }
    ENROLLMENT {
        string format
    }
    LESSON {
        string status
    }
    ATTENDANCE {
        string status
    }
    BALANCE_ENTRY {
        int lesson_unit_change
    }
    PAYMENT_REQUEST {
        string status
    }
```

[Mermaid source](diagrams/conceptual-database.mmd)

This is a conceptual view, not an exhaustive list of foreign keys. For example, the inquiry that originally created a student and later inquiries linked to an existing student are distinct relationships.

A payment request can have at most one payment-credit balance entry. A multi-lesson purchase uses one entry containing the number of credited lessons. Other balance-entry types have no payment request. Staff activity always has a staff author; the initial public inquiry creates a lead, not a staff activity event.

| Domain | Responsibilities |
|---|---|
| Staff user and session | Two staff roles, account status, server-side sessions |
| Lead and activity | Inquiry state, operation history, links to student and enrollment |
| Student | A reusable learner record |
| Study group and enrollment | Course, individual or group format, teacher assignment, group participation |
| Lesson and attendance | The scheduled lesson and a saved per-enrollment roster |
| Balance entry | Lesson-unit credits, debits, and supported historical adjustments |
| Payment request | Invoice identity and frozen payment terms |
| Payment receipt | Confirmed money received, linked to a lesson-unit credit |
| Service charge | The frozen monetary value of an eligible delivered service |
| Allocation | Coverage of a charge by a specific paid package unit |
| Expense | A separately recorded cash expense |

An **accounting payment receipt** is the school's internal record of money received. It is not the same document as the **tax receipt** the payment provider issues.

## Entity boundaries that matter

### Student versus enrollment

A student can have multiple enrollments. The course, individual or group format, teacher assignment, and lesson balance belong to the enrollment.

Several legitimate inquiries can refer to one student, and a shared family contact doesn't by itself make two inquiries duplicates.

### Individual versus group lessons

An individual lesson references an enrollment. A group lesson references a group, and each enrolled participant's attendance is stored separately.

The saved roster matters: a later membership change must not silently redefine who took part in an earlier lesson.

### Lesson balance versus money

The lesson balance is the sum of lesson-unit ledger changes. It is not a bank balance, a reservation system, or a monetary debt calculation.

The application shows the current balance, the number of scheduled lessons, scheduled lessons that may not be covered yet, additional planning capacity, and negative lesson units. Staff can schedule beyond the currently paid units.

## Lesson lifecycle

Lesson status and attendance are tracked separately. The lesson moves through its own states, while each enrolled participant has an attendance status that determines the financial effect at completion. In a group lesson, participants can have different attendance outcomes.

```mermaid
stateDiagram-v2
    [*] --> Scheduled: Validated scheduling
    Scheduled --> Scheduled: Reschedule after version and conflict checks
    Scheduled --> Scheduled: Update allowed attendance or group roster
    Scheduled --> Cancelled: Authorized cancellation
    Scheduled --> Completed: Lesson ended and final attendance supplied
    Cancelled --> [*]
    Completed --> [*]
    note right of Scheduled
        School time zone applies.
        New lessons last 50 minutes.
        Teacher break is at least 10 minutes.
        Planning does not reserve lesson credit.
        Rescheduling keeps the scheduled status.
    end note
    note right of Completed
        Attendance is saved per enrollment.
        Present - one lesson-unit debit, valued when a price basis exists.
        Absent or excused - no new debit under current policy.
        Related status, attendance, debit, and finance writes commit together.
        Matching replay returns saved success; changed attendance is rejected.
        Failures before commit roll back; uncertain outcomes require reconciliation.
        Current APIs do not edit, reschedule, or cancel completed lessons.
    end note
```

[Mermaid source](diagrams/lesson-lifecycle.mmd)

| Attendance at completion (per enrollment) | Effect under current policy |
|---|---|
| Present | One lesson-unit debit, with a monetary valuation when a valid price basis exists |
| Absent | No new debit |
| Excused | No new debit |
| Pending | The lesson can't be completed yet |

A matching completion replay returns the saved result. A replay with different attendance is rejected. Completed lessons cannot be edited, rescheduled, or canceled through the current application APIs.

The schema also accepts the legacy `rescheduled` status. Current reschedule handlers update the same lesson and keep it `scheduled`; the diagram shows the active workflow rather than every schema-compatible historical state. Attendance values are `pending`, `present`, `absent`, and `excused`. Completion requires final attendance for the relevant participant or saved group roster.

Historical timestamps and recorded durations are preserved unless an authorized reschedule explicitly updates the lesson under the current scheduling policy. Absences recorded under an earlier policy keep their original accounting.

## Transactional safeguards

Critical operations use combinations of:

- Fresh session and role checks inside the transaction.
- Ordered row locks on the relevant parent and child entities.
- Advisory locks for scheduling and operation coordination.
- Version checks that reject stale forms.
- Unique keys for operation identifiers, payment credits, and lesson debits.
- A single rollback for lesson status, attendance, debits, and financial posting.

These safeguards protect matching replays and reject conflicting intent. Failures before commit roll back related writes. An uncertain commit outcome must be reconciled against the stored result before retrying.

Registration, payment posting, financial writes, and lesson-accounting paths explicitly use READ COMMITTED with the applicable row and transaction-level advisory locks; financial report reads use REPEATABLE READ. Other handlers that use a plain BEGIN inherit the database session default. This is not a blanket SERIALIZABLE guarantee. Consistent lock ordering reduces deadlock risk; retryable database failures are still handled.

## Monetary representation

PostgreSQL stores invoice amounts in `payment_requests.amount` as `NUMERIC(12,2)` rubles. The four financial fact tables store `amount_kopecks` as `BIGINT` kopecks. Invoice pricing snapshots are `JSONB` with monetary minor-unit values encoded as strings; lesson-unit changes use `INTEGER` and are not money.

Application calculations use integer minor units and `BigInt` where appropriate; monetary API values are serialized as strings. Receipt JSON uses a numeric line total for the provider protocol, with an exact-value round-trip check. This does not mean every JavaScript monetary representation is a BigInt.

An immutable invoice pricing snapshot preserves the service category, format, price basis, quantity, and total. Validation checks that the quantity multiplied by the frozen unit price equals the invoice total.

Paid package units are consumed in a deterministic order. Any remainder in minor units is distributed deterministically, so the unit values add up exactly to the package amount.

## Financial interpretation

- A pending invoice is not money received.
- Advances are a derived balance of confirmed receipts not yet allocated to service charges, not a separate transaction type. Period reports apply the relevant reporting cutoff.
- Service valuation and payment allocation are different events.
- Covering an existing charge must not recognize that service value a second time.
- A lesson debit without a known monetary basis stays unvalued instead of being assigned an invented zero value.
- Negative lesson units are never converted into money by multiplying them by the current price.

This is specialized operational accounting for one school, not a general double-entry accounting system.

## Boundaries

The allocation model is deliberately narrow. Later coverage of a charge uses exact-value matching, and there is no general partial-payment or repricing engine.
