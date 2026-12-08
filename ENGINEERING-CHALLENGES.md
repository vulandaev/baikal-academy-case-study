# Engineering Case Studies

[Back to the case study](README.md)

Eight problems from building and running Baikal Online School. Each case covers what went wrong or could go wrong, the solution that shipped, how it was validated, and the trade-offs. The application is a single Next.js app backed by PostgreSQL.

**My role in these cases:** I defined the requirements and business rules, evaluated the approaches the AI coding agents proposed, organized the testing, and made the release decisions. AI coding tools generated substantial portions of the implementation and supported code-level reviews; I integrated the work and remained accountable for release outcomes. Test counts come from release test reports in the private repository.

## 1. Atomic student registration and initial enrollment

### Problem

Staff could create a student record without an enrollment. The app reported success, but the student never appeared in the teacher's list, because teacher lists are scoped through teaching assignments.

I set the requirements for the fix. Registration isn't finished until the student has a visible, usable enrollment. The course and the individual or group format must be explicit. An existing student must be linked rather than registered again. The fix also had to preserve existing students, financial references, staff permissions, and legitimate additional courses for the same student.

### Solution

Registration became one domain transaction instead of two separate UI actions. Inside a single PostgreSQL transaction, the server:

1. Locks and re-checks the current actor, session, and inquiry.
2. Links an existing student or creates a new one.
3. Creates or confirms the first enrollment.
4. Updates the inquiry and appends operation history.

Individual enrollments are assigned to the authorized teacher. A group selection is checked on the server against the course and the teacher's assignment.

```mermaid
sequenceDiagram
    actor Staff as Staff member
    participant App as Next.js application
    participant DB as PostgreSQL
    Staff->>App: Submit registration with course and format
    App->>App: Authenticate and check permissions
    App->>DB: BEGIN and lock current actor, session, and lead
    DB-->>App: Current lead and operation history
    alt Operation ID already recorded for this lead
        App->>DB: Compare business intent and linked enrollment
        alt Intent matches
            App->>DB: COMMIT without new writes
            App-->>Staff: HTTP 200, original student and enrollment
        else Intent differs
            App->>DB: ROLLBACK
            App-->>Staff: HTTP 409 Conflict, no new registration changes
        end
    else New operation
        App->>App: Validate version, course, format, and assignment
        alt Validation fails
            App->>DB: ROLLBACK
            App-->>Staff: Error, no registration writes
        else Selection is valid
            App->>DB: Link existing student or create student
            App->>DB: Create or confirm matching enrollment
            App->>DB: Update lead and append activity
            alt A write fails before commit
                App->>DB: ROLLBACK
                App-->>Staff: Error, related registration writes rolled back
            else All required writes succeed
                App->>DB: COMMIT
                App-->>Staff: Confirm student and enrollment after commit confirmation
                Staff->>App: Open assigned student list
            end
        end
    end
    Note over Staff,DB: An uncertain response is recovered with the original operation ID, not a new registration.
```

[Mermaid source](diagrams/student-registration.mmd)

Safeguards:

- Any enrollment failure also rolls back the new student.
- Version checks reject stale forms.
- A stable operation ID makes a matching retry return the original result. Reusing it with different valid business intent returns HTTP 409 and makes no new registration changes.
- A possible match with an existing student requires an explicit staff decision.

### Validation

Atomic intake release (`307ea50`): 353/353 offline tests across 12 selected suites, 31/31 PostgreSQL integration test groups, 8/8 Chrome browser groups, six browser-driven SQL cross-checks, and a successful build on Node.js 22. Browser checks confirmed that a new student appears immediately and that navigation works without logging in again.

### Trade-offs

- Possible-match detection is not a general identity-resolution service.
- Teacher visibility stays assignment-based by design.
- Reusing an existing student and adding another course are separate, explicit actions.

## 2. Recoverable public inquiries

### Problem

A network failure can hide a successful database insert. If the browser then retries with a new operation ID, the school ends up with a duplicate inquiry.

The requirements:

- A clear sending and result state.
- Double-submit protection.
- Recovery of an unfinished submission after a page reload.
- Room for legitimate separate inquiries from the same household.

The browser must not store names, contact details, or the form payload, and an HTTP success status alone doesn't prove the application accepted the inquiry.

### Solution

Operation identity is kept separate from form data:

- Before sending, the client stores only an operation ID and its pending or confirmed state.
- The client treats a submission as complete only after an explicit success result from the API. Uncertain outcomes stay available for retry.
- The server enforces one inquiry per operation ID. When an ID is reused, the server compares the normalized fields. Different content returns a conflict, and the user is offered an intentional path to submit a new inquiry.

A busy state blocks repeated clicks and submissions. With the saved operation ID available, a timeout or lost response preserves the same inquiry for retry rather than silently starting another one. This is operation-level recovery, not universal duplicate detection.

### Validation

Public lead recovery release (`de5d5cb`): 271/271 combined targeted offline tests across seven selected files, 26/26 PostgreSQL integration test groups, 8/8 mobile Chrome groups, and a successful build. The scenarios included changed retries, concurrent requests, and separate inquiries that share contact details.

### Trade-offs

- Recovery keeps the submission's identity, not its personal data, so users may need to re-enter the form.
- Recovery depends on browser storage being available.
- Rate limits still apply to retries.
- The optional inquiry mirror is best-effort and can delay the response.

## 3. Concurrent lesson completion and financial allocation

### Problem

Two completion requests racing each other could debit the same lesson twice or consume the same paid lesson unit. If financial posting failed partway through, attendance and balances could end up out of sync.

The business rules I defined for completion:

- Keep the current attendance policy and historical records intact.
- Allow negative lesson balances.
- Don't treat scheduling as a reservation of paid lessons.

Individual and group lessons share financial resources but follow different ownership and roster rules.

### Solution

Completion writes the lesson status, saved attendance, the applicable lesson-unit debit, and the related financial records in one transaction.

- **Lock order.** Parent entities are locked first, then lesson, attendance, and debit state, then access to paid package units. Consistent lock ordering reduces deadlock risk; retryable database failures are still handled.
- **Database invariants.** Unique constraints back up the locks, so a lesson/enrollment pair can't be debited twice and a paid unit can't be allocated twice, even if a disabled button fails to stop a second click.
- **Deterministic selection.** Paid package units are consumed in a deterministic order.
- **Safe replays.** A matching completion replay returns the saved result. A replay with different attendance is rejected.
- **History stays history.** Absences recorded under an earlier policy keep their original accounting instead of being recalculated.

If a financial write fails before commit, related completion writes roll back together. An uncertain commit outcome must be reconciled against the stored result before retrying.

### Validation

Balance and responsive UI release (`e731d1a`): 987/987 tests across 35 files in the full available offline regression run. Its PostgreSQL test set includes 25 scenario groups covering concurrent completion, duplicate-allocation rejection, late credit, and rollback. Three identity/schema groups also passed. Those independent SQL results were retained after source checks confirmed the covered server code was unchanged; four browser SQL-check groups were repeated after UI polish.

### Trade-offs

When a student is present and no credit exists, completing the lesson can push the lesson balance negative, and the lesson's monetary value can stay unknown. Neither is converted into a debt at today's price.

## 4. Idempotent payment callback processing

### Problem

Payment notifications can repeat, arrive concurrently, or arrive again after a commit whose response was lost. A confirmed invoice must credit the right enrollment exactly once, and a browser success redirect must never count as a payment. The callback runs with provider authority rather than a staff session, so it can't depend on a teacher's current assignment.

### Solution

1. Verify the protocol first: signature, amount, invoice identity, and mode.
2. Lock the enrollment and then its invoice, and confirm the event matches the frozen invoice terms.
3. Post the invoice confirmation, lesson credit, and accounting payment receipt in one transaction.
4. Acknowledge the provider only after the commit.

A repeated valid notification verifies the existing posting and gets acknowledged without another credit. A concurrent request may receive HTTP 503 while the transaction gate is busy; a later retry verifies the committed result. A tampered or mismatched notification can't post money or credit. Separate valid invoices remain separate payments.

The sequence diagram is in [Payment integration](PAYMENT-INTEGRATION.md#processing-sequence).

### Validation

Payment receipt release (`076d05f`): 213/213 targeted offline tests and 35/35 PostgreSQL integration test groups, covering callback replay, concurrent delivery, posting failure, and a lost commit response. In production, I verified a real payment, including the lesson credit, the resulting balance, and the automatic tax receipt.

### Trade-offs

The guarantee is replay-safe financial effects, not exactly-once delivery. Failed requests return non-success HTTP responses without the provider success acknowledgment. An uncertain commit result requires reconciliation. Actual provider retry timing and attempt counts were not independently verified.

## 5. Immutable pricing snapshots and historical accuracy

### Problem

If old invoices or completed lessons were recalculated at today's prices, historical money and lesson values would change silently.

The requirements:

- New invoices use authoritative server-side prices.
- Existing invoice terms and historical service values stay fixed.
- Minor-unit arithmetic reconciles exactly.
- An unknown historical price stays distinguishable from a real zero.

Course aliases and individual or group formats needed consistent normalization, and client-provided totals had to be validated rather than trusted.

### Solution

- Each invoice stores a pricing snapshot: a versioned price basis, the quantity, and the total. Validation requires quantity × unit price to equal the total.
- Database guards block unsupported changes to frozen terms, so catalog changes never rewrite an existing invoice.
- Payments, service valuations, and allocations are recorded as separate facts. Covering a charge that was already valued doesn't recognize its value a second time.
- When a package price doesn't divide evenly, the remainder in minor units is distributed deterministically, so unit values add up exactly to the package amount.
- A debit without a known price stays unvalued instead of being priced at zero.

### Validation

Pricing, allocation, and lifecycle tests cover historical terms, exact totals, rounding boundaries, and transaction invariants. Production acceptance confirmed consistent financial-summary results; no figures are published.

### Trade-offs

The allocator is deliberately narrow, with no partial payments, refunds, or repricing. This is operational accounting for one school, not a double-entry accounting system.

## 6. Tax receipt line items in the payment integration

### Problem

The payment provider generates the school's tax receipts from service line items in the checkout request. A successful payment and a school credit didn't prove that the provider had received the line items it needs.

The requirements: send the required item data, keep the existing callback behavior, derive service terms on the server, and never reprocess payments that were already confirmed.

### Solution

Checkout builds provider-confirmed NPD line items with `tax: "none"` from the frozen pricing snapshot and includes them in the signed hosted-checkout request. The line amount covers the full quantity and must equal the invoice total. Receipt data is part of the outgoing signature, so it is encoded exactly as the provider's contract requires. Notification signature rules and financial posting stay unchanged.

Client input can't change trusted service terms, and payment links that were already issued are not silently rewritten. Details are in [Payment integration](PAYMENT-INTEGRATION.md).

### Validation

A provider preview confirmed the line items for single- and multi-lesson invoices without completing a payment. In production, I verified a real payment for one group lesson. The tax receipt was created automatically, and the lesson balance updated as expected.

### Trade-offs

- This validates the real single-lesson scenario, not every receipt case. Receipt delivery timing/channel and income visibility in the separate tax application were not independently verified. Package-prepayment tax treatment remains unconfirmed; the multi-lesson preview only checked itemization.
- Test mode uses separate credentials, and test payments are not completed unless notifications are routed to an isolated environment.
- Changing a local status doesn't revoke a payment link the buyer already has.

## 7. Time-zone-correct scheduling

### Problem

Native date and time inputs behaved differently across operating systems and browsers, including AM/PM interpretation and awkward time entry. Staff may also work in different browser time zones.

The requirements:

- Unambiguous 24-hour school time.
- Any minute can be selected.
- The school's time zone is preserved.
- Lesson duration and minimum break rules are enforced.
- Historical timestamps and recorded durations are preserved unless an authorized reschedule explicitly updates the lesson under the current scheduling policy.

Individual and group scheduling also had to detect conflicts the same way.

### Solution

- Staff pick school wall-clock time, with the time zone shown explicitly. The server resolves it to an absolute timestamp in PostgreSQL.
- A shared calendar with separate 24-hour hour and minute selectors replaces native time inputs for lessons.
- Conflict checks use saved lesson durations and the teacher break, and competing schedule changes for the same teacher are serialized.
- Invalid dates, past times, overlapping intervals, stale versions, and unsafe repeats are rejected or require recovery. Opening a reschedule form doesn't change the lesson, and a lesson that crosses midnight shows its end date explicitly.

### Validation

Calendar testing included 18 PostgreSQL integration test groups, 8 Chromium and 8 Firefox browser groups, and several locale and time-zone combinations. Responsive QA checked field visibility, calendar placement, and spacing in adjacent table elements.

### Trade-offs

A custom picker adds accessibility and maintenance work. Formal Safari/macOS and physical iOS/Android QA is not documented in the retained release evidence.

## 8. Controlled production releases and backup validation

### Problem

The live system handles real school operations, the development workspace often contained unfinished changes, and deployment starts automatically once code reaches the release branch. A successful Git push isn't proof of a successful deployment, and a downloaded backup file isn't proof that the data can be restored.

### Solution

Releases follow a gated process that I control:

- Each release starts from an isolated candidate built on the verified production base, never from the working directory.
- It ships an explicit file allowlist with hashes, after release-specific tests and a production build.
- Publication requires explicit approval. A changed base or an unexpected file stops the release.
- A release counts as deployed only after the deployed version, service health, and read-only smoke checks are confirmed.
- Rollback is a reviewed revert commit, with no history rewriting or force-push. It keeps the live database, including payments and attendance recorded after the release.

To check recoverability, a logical backup was restored into an isolated, temporary PostgreSQL instance and checked for restore errors, expected schema objects, data fidelity, and integrity.

The release workflow diagram is in [Deployment](DEPLOYMENT.md#release-workflow).

### Validation

The backup restore passed its checks. The payment receipt release went through this process and was accepted in production.

### Trade-offs

- One logical restore doesn't prove every recovery path. Physical backups, database roles, and full infrastructure recovery haven't been exercised.
- Release checks run locally rather than in a CI pipeline.

---

See [Testing](TESTING.md) for all release results, [Payment integration](PAYMENT-INTEGRATION.md) for protocol details, and [Deployment](DEPLOYMENT.md) for the release and rollback workflow.
