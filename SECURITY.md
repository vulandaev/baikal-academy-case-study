# Security and Public Disclosure

[Back to the case study](README.md)

## Scope

This document describes implemented safeguards at a conceptual level. It is not a penetration-test report or a compliance certification, and it doesn't claim that no vulnerabilities remain.

The production application is a live school service. This repository contains no source code, credentials, or student information, and it doesn't authorize any testing of that service.

## Implemented safeguards

### Staff authentication

- Passwords are verified with bcrypt.
- Random session tokens are stored in the database only as one-way hashes.
- Staff sessions are checked on the server, including whether the account is active.
- Session cookies are HttpOnly and SameSite=Lax, with Secure enabled when the application runs with NODE_ENV=production. These are code-level settings, not a fresh inspection of a live response.
- An administrator's password reset revokes the affected teacher's sessions.

### Authorization

There are two staff roles: administrator and teacher. Teachers can be granted explicit permissions for inquiries, student management, and payment requests.

Domain queries scope teacher access to their teaching assignments. Permission to manage payment requests doesn't grant access to the administrator's financial workspace.

Sensitive workflows re-check the session, actor identity, permissions, and current ownership inside the transaction.

### Request and state integrity

State-changing workflows use combinations of canonical-origin checks, expected-actor checks, operation IDs, and version checks.

Public endpoints use request bounds and rate limiting. These controls reduce accidental duplicate submissions and excessive load. They are not a complete abuse-prevention system.

### Persistence and financial integrity

- Parameterized database access.
- Explicit transaction boundaries.
- Ordered locks for competing domain changes.
- Unique constraints and immutable financial facts.
- Frozen invoice pricing and checkout terms.
- Payment notifications verified before any financial posting.
- Database TLS with certificate verification in production.

### Test isolation

Sensitive integration tests used synthetic records and explicitly identified test databases. Production callbacks and real payments were never used as automated test fixtures.

## What this repository excludes

- Production source code and its history.
- Student, parent, and teacher information.
- Real financial figures and payment identifiers.
- Tax receipts, QR codes, signed checkout URLs, and screenshots of personal records.
- Credentials, configuration values, database dumps, and raw operational logs.
- Internal machine paths, network addresses, and private service endpoints.
- Details of security weaknesses that could help an attacker.

## Ongoing work

Security work is ongoing, with a focus on observability, dependency maintenance, and recovery preparation.

## Reporting a concern

Please don't post secrets, personal records, exploit details, or sensitive findings in public issues. Use GitHub's private vulnerability reporting if it is enabled for this repository, or contact me privately on [LinkedIn](https://www.linkedin.com/in/vladimir-ulandaev/) to agree on a secure channel.

This case study doesn't authorize scanning, account testing, or payment attempts against the live school.
