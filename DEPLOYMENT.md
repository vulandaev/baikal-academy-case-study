# Deployment and Operations

[Back to the case study](README.md)

## Runtime and deployment

The application runs on Timeweb Cloud App Platform, a managed hosting platform, with managed PostgreSQL. It uses the standard Next.js production build and start commands.

Deployment is Git-based: the platform builds and deploys automatically when a release reaches the deployment branch. The platform pipeline deploys but doesn't run the test suite; tests run before a release is approved.

This repository contains no deployment credentials, infrastructure configuration, or runnable production image.

## Release workflow

```mermaid
flowchart TD
    Candidate["Isolated candidate from a verified production base"]
    QA["Release-specific tests and production build"]
    Artifact["Approved file list, patch, and hashes"]
    Gate{"Preflight passed and release approved?"}
    Abort["Stop: nothing is published"]
    Publish["Clean, isolated publish copy"]
    Git["Verify staged files and create one release commit"]
    Push["Fast-forward push, no force-push"]
    Cloud["Automatic platform build and deployment"]
    Verify{"Release, service health, and read-only smoke checks OK?"}
    Accept["Record production acceptance"]
    Diagnose["Stop and preserve safe diagnostics"]
    RollbackGate{"Code rollback approved?"}
    Revert["Reviewed revert commit and push (database unchanged)"]
    Hold["Hold release actions and assess the next step"]
    FixForward["New fix-forward candidate with separate approval"]
    Candidate --> QA --> Artifact --> Gate
    Gate -->|"No"| Abort
    Gate -->|"Yes"| Publish --> Git --> Push --> Cloud --> Verify
    Verify -->|"Yes"| Accept
    Verify -->|"Critical regression"| Diagnose --> RollbackGate
    RollbackGate -->|"Yes"| Revert --> Cloud
    RollbackGate -->|"No"| Hold
    Hold -.->|"Only with separate approval"| FixForward -.-> Candidate
```

[Mermaid source](diagrams/deployment-rollback.mmd)

## Release preparation

The release process uses these steps:

1. Start from a known, verified production base.
2. Build an isolated candidate instead of using an unfinished development directory.
3. Define the exact file set and patch.
4. Run release-specific tests and a production build on the target runtime.
5. Check file hashes and staged content.
6. Decide on publication, taking current service conditions and backup availability into account.
7. Get explicit approval before the release commit and push.

Source code, database schema, and external configuration changes are separate scopes. A code-only release never runs a migration silently.

## Publication and acceptance

A successful Git push doesn't mean the release is deployed. A release counts as accepted only after the deployment is confirmed and read-only checks pass for the service and both staff workspaces.

For the payment receipt release (`076d05f`), I confirmed the successful deployment, the running service, both staff workspaces, and the existing operational views. A real payment with an automatic tax receipt was verified separately afterward.

## Backup validation

A logical backup was restored into an isolated, temporary PostgreSQL 18 instance. The check covered the dump format, restore errors, expected schema objects, data fidelity, and technical integrity. The temporary instance was removed afterward.

What this does and doesn't prove:

- A successful logical restore doesn't prove recovery from every physical backup.
- A logical dump doesn't necessarily include global roles and all privileges.
- A backup reflects the state at capture time, not later schema changes.
- Full infrastructure and configuration recovery is a separate responsibility.

No backups, database contents, raw logs, or recovery credentials are included here.

## Code-only rollback

For a release without schema changes, rollback is a reviewed revert commit followed by a normal deployment. It keeps the current database, including payments, lesson history, attendance, and balances recorded after the release. Restoring an older database would risk losing legitimate later activity, so it is not part of a normal code rollback.

Rollback requires its own approval. If rollback is not approved, release actions stop while the next step is assessed. A fix-forward change needs a new candidate, validation, and separate approval; refusing rollback does not authorize another publication. If unrelated commits landed afterward, the affected code is reviewed instead of resetting history or force-pushing.

If a release breaks payment-link generation, staff must also stop sharing affected links while valid incoming payments continue to be processed. Reverting code doesn't revoke a link the provider has already issued.

## Operating limits and next steps

This case study makes no uptime SLA or tested high-load capacity claim, and full infrastructure disaster recovery has not been exercised. Next steps include clearer health and release signals, structured event timing, recovery exercises, and ongoing dependency maintenance. See the [Roadmap](ROADMAP.md).
