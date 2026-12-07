# Testing and Validation

[Back to the case study](README.md)

## Where the numbers come from

The metrics and results below were collected on December 6, 2026, from the private repository at production release `076d05f`, its test sources, and the stored release test reports. They are summaries; this documentation repository can't run the tests.

## Project metrics

The counts cover the files and history reachable from release `076d05f`.

| Measure | Count | Definition |
|---|---:|---|
| Commits | 64 | Reachable from the release |
| Tracked files | 228 | Application, tests, SQL, docs, assets, and lockfile |
| Application pages | 24 | App Router page modules |
| Public pages | 10 | Pages outside the staff workspaces |
| Staff pages | 14 | Administrator and teacher page modules |
| API route modules | 40 | Route modules in the API tree |
| HTTP handlers | 44 | Exported method handlers; some routes export more than one method |
| Library modules | 35 | JavaScript modules in the domain and helper library |
| Database tables | 15 | Tables defined by the release's migration files |
| SQL migrations | 10 | Migration files in the release |
| Top-level test scripts | 41 | Files matching `scripts/test-*` directly under `scripts`: 40 JavaScript modules and one PowerShell script |

These numbers measure engineering scope, not users, revenue, throughput, or availability.

The JavaScript test files comprise 36 modules importing the built-in Node.js test runner and four standalone opt-in integration runners. The PowerShell script checks the local launcher. Additional nested integration helpers are outside the 41-file count. Offline runs use `node --test` and assertions from `node:assert/strict`; a test file, a reported test, an assertion, and an integration group are different units.

## Levels of validation

| Level | What it shows | What it doesn't show |
|---|---|---|
| Offline function and component tests | Calculations, state transitions, and UI contracts | Real database or browser behavior |
| Handler tests with in-memory database models | Application paths and modeled transaction outcomes | Real PostgreSQL execution |
| PostgreSQL integration tests | Real SQL, constraints, locks, and transaction outcomes | Full browser interaction, unless a browser is involved |
| Browser QA | User interactions in the stated browser and configuration | Untested browsers or physical devices |
| Build check | The candidate builds on the target runtime | A successful cloud deployment |
| Production acceptance | Real workflow outcomes in the deployed system | A row-level data audit or infrastructure verification |

## Release results

| Release | Offline tests | PostgreSQL integration | Other checks |
|---|---|---|---|
| Atomic intake (`307ea50`) | 353/353 across 12 selected suites | 31/31 groups | Chrome 8/8 groups; six browser-driven SQL cross-checks; build passed |
| Public lead recovery (`de5d5cb`) | 271/271 across seven selected files, run together | 26/26 groups | Mobile Chrome 8/8 groups; build passed |
| School time picker and public UI (`2c382ef`) | 966/966 across 34 files in the full available offline run; 66/66 focused checks | 18 calendar groups reused from the unchanged, previously accepted calendar release | Calendar: Chromium 8 and Firefox 8 groups; public UI 17 groups; build passed |
| Balance and responsive UI (`e731d1a`) | **987/987** across 35 files in the full available offline run | 25 scenario groups plus three identity/schema groups | Browser 36/36 groups; responsive matrix 24/24; four browser SQL-check groups; build passed |
| Payment receipts (`076d05f`) | **213/213** targeted | **35/35 groups** | Provider line-item preview; production acceptance; build passed |

How to read this table:

- Each row is a separate release. **Don't add the counts together**: test sets overlap and change between releases.
- A **PostgreSQL integration group** is a scenario, such as two concurrent notifications for one invoice, run against a real database with several assertions. Browser group counts are separate; neither measure is a count of individual assertions.
- The 353-test intake run and the 271-test combined public-lead run were selected regressions, not full-project suites. Combined means the seven selected files ran together, not that earlier release counts were added.
- The 966- and 987-test runs were the full available offline sets for their respective candidates, excluding opt-in database runners and separate browser/build checks. The 66 focused checks overlap the full set and are not added to it.
- The 987-test regression run belongs to the balance and responsive UI release. The payment receipt release ran a targeted set of 213 offline tests and did not rerun the full offline suite.

## Failure scenarios covered

- Missing or invalid enrollment requirements.
- Registration rollback when the initial enrollment fails.
- Repeated and concurrent registration requests.
- Access denial for teachers outside their assignments.
- Stale forms and version conflicts.
- Lost responses after a successful write or commit.
- Concurrent lesson completion without reusing a paid unit.
- Rollback when related financial posting fails.
- Payment signature and amount mismatches.
- Repeated and concurrent notifications for one invoice.
- Legacy checkout terms and changed operation intent.
- Exact monetary totals and receipt encoding.
- Scheduling boundaries, minimum breaks, and school-time conversion.
- Responsive table geometry, beyond a generic overflow check.

## Browser coverage

Browser testing covered Chromium and Firefox on Windows. Calendar checks varied the locale and time zone. Responsive checks covered desktop, tablet-sized, and mobile-sized viewports.

Some browser scenarios ran against real PostgreSQL. The 17 public UI groups in `2c382ef` used a real browser, the real handler and rate limits, and a synthetic in-memory store, not PostgreSQL. The eight mobile Chrome groups in `de5d5cb` also used synthetic in-memory API storage; its 26 PostgreSQL groups were a separate run.

## Test isolation

Integration tests ran against explicitly identified test databases with synthetic data, isolated from production. Builds were verified on Node.js 22.

Failures in test setup or harnesses were recorded as failures and fixed separately, never counted as passing product checks. PostgreSQL results from an earlier release were reused after UI-only changes only when the business logic they cover was verified as unchanged.

## Production acceptance

For the payment receipt release, production acceptance covered the deployment, administrator and teacher access, existing operational views, and a real single-lesson payment with an automatic tax receipt and the correct lesson-balance effect. A later administrator review confirmed consistent financial-summary results. No customer identifiers, financial figures, or receipt documents are included.

## Known limitations

- Production acceptance was a workflow-level check. It didn't include a review of the provider's raw notification log or a row-level audit of the production ledger.
- The tax receipt was verified for one real single-lesson scenario, not for every receipt case. Receipt delivery timing/channel and income visibility in the separate tax application were not independently verified.
- Package-prepayment tax treatment remains unconfirmed. A successful multi-lesson itemization preview is not tax acceptance.
- Formal Safari/macOS and physical iOS/Android QA is not documented in the retained release evidence. Viewport and touch emulation do not replace it.
- There is no complete CI regression pipeline. Release tests run locally, not automatically on every push.

## What is not claimed

- An additive total of unique tests across releases.
- Any code-coverage percentage.
- Load-test results, latency targets, uptime, or an SLA.
- A runnable test environment in this documentation repository.
