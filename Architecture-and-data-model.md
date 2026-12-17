# Architecture and data model

GrantLapse separates database access decisions, database engine operations and lifecycle reconciliation. The
web application provides same-origin access to the operator's authenticated REST endpoints. The operator
validates identities through Kubernetes TokenReview, and writes grant status through the protected status
subresource.

```mermaid
flowchart LR
    R["Requester"] --> D["Angular dashboard"]
    A["Approver"] --> D
    D -->|OIDC / PKCE| I["Identity provider"]
    D -->|Bearer / HTTPS| Q["Quarkus API"]
    Q -->|TokenReview / request operations| K["Kubernetes API"]
    K -->|Admission review| Q
    K -->|Watch access requests| C["Operator reconciler"]
    C --> E["Engine adapter"]
    E --> P[("PostgreSQL")]
    E --> M[("MySQL")]
    E --> S[("SQL Server")]
    C -->|Owned Secret / status| K
    C -->|Audit events| L[("PostgreSQL audit ledger")]
    L -->|Delivery outbox| N["Notification worker"]
    Q -->|Filtered history| L
    N --> W["HTTPS webhook"]
    N --> T["SMTP"]
```

## Logical Kubernetes resource model

These are namespaced Kubernetes objects. References are resource names resolved by the controller. They are
not physical foreign keys in PostgreSQL.

```mermaid
erDiagram
    DATABASE_SERVER ||..o{ ACCESS_POLICY : supplies
    ACCESS_POLICY ||..o{ ACCESS_REQUEST : governs
    ADMIN_SECRET ||..o{ DATABASE_SERVER : authenticates
    ACCESS_REQUEST ||--o| CREDENTIAL_SECRET : owns
    DATABASE_SERVER {
        string name
        string engine
        string host
        int port
        string database
        string adminSecretRef
    }
    ACCESS_POLICY {
        string name
        string serverRef
        string role
        int maxDurationMinutes
        string requesters
        string approvers
    }
    ACCESS_REQUEST {
        uuid uid
        string policyRef
        string requester
        int durationMinutes
        string phase
        string expiresAt
        string credentialSecretRef
    }
    ADMIN_SECRET {
        string name
    }
    CREDENTIAL_SECRET {
        string name
        uuid ownerUid
    }
```

An approved or active request binds the server UID, role and expiration time. A request may have no credential
Secret, and the reconciliation finalizer prevents deletion while cleanup is pending.

## Legal state transitions

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Approved
    Requested --> Denied
    Requested --> Revoked
    Requested --> Failed
    Approved --> Active
    Approved --> Expired
    Approved --> Revoked
    Approved --> Failed
    Active --> Expired
    Active --> Revoked
    Active --> Failed
    Denied --> [*]
    Expired --> [*]
    Revoked --> [*]
    Failed --> [*]
```

Requested, Approved and Active are the nonterminal phases. Terminal phases may still have pending removal
until the controller clears the credential reference and finalizer.

## Physical audit database ERD

Flyway creates two tables in the optional dedicated PostgreSQL audit database. The audit table is append-only
and the notification table stores per-event, per-channel delivery state.

```mermaid
erDiagram
    GRANTLAPSE_AUDIT ||--o{ GRANTLAPSE_NOTIFICATION : queues
    GRANTLAPSE_AUDIT {
        uuid id PK
        varchar namespace
        uuid request_uid
        varchar request_name
        varchar policy
        varchar requester
        varchar event
        varchar phase
        varchar actor
        timestamptz occurred_at
    }
    GRANTLAPSE_NOTIFICATION {
        uuid event_id PK, FK
        varchar channel PK
        integer attempts
        timestamptz next_attempt
        timestamptz lease_until
        timestamptz delivered_at
    }
```

A unique event ID makes projection idempotent. The delivery table has a composite key of event ID and channel.
Neither table contains temporary database credentials.

## Repository layout

| Path | Responsibility |
| --- | --- |
| `core/` | Grant durations and legal state transitions without framework dependencies |
| `engines/` | Database-specific grant, session termination and removal adapters |
| `operator/` | Kubernetes controller, admission, REST endpoints, audit persistence and notifications |
| `web/` | Public server-rendered site, Angular workspace and browser-side security |
| `charts/grantlapse/` | CRDs, RBAC, TLS, deployments and optional ingress |
| `scripts/` | CRD, lifecycle, admission and chart integration fixtures |
| `docs/` | Threat model, roadmap, alert rules and screenshots |

The [source code](https://github.com/ahmershahdev/grantlapse) is the authoritative implementation.
