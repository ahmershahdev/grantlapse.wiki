# Security and operations

## Trust boundaries

Namespace administrators define policies, database endpoints and predefined grant roles. Kubernetes
authenticates submitters, the admission webhook stamps the identity, and the operator checks TokenReview
audience and independent approval before provisioning a login. Ordinary requesters receive narrowly scoped
creation permissions. Policy writes, status changes, Secret reads and lifecycle metadata are privileged.

The browser uses OIDC authorization code with PKCE, explicitly authenticated HTTPS requests, cross-origin
checks, nonce-based CSP, limits and no-store responses for authenticated APIs. Public immutable assets are
fingerprinted, while crawler documents revalidate through content-derived ETags. The offline worker caches the
public fallback and versioned assets only.

## Engine behavior

| Engine | CI versions | Removal behavior |
| --- | --- | --- |
| PostgreSQL | 17, 18, 19 | Native password expiry, disable logins, end sessions and drop the role |
| MySQL | 8.4, 9.7 | Lock the account, terminate sessions and drop the user |
| SQL Server | 2022, 2025 | Disable login, terminate sessions, drop mapped user and login |

MySQL and SQL Server rely on the running reconciler to enforce minute-level expiry. PostgreSQL password expiry
restricts new password authentication; established sessions may continue during an operator outage until
reconciliation terminates them. Connection TLS is verified. Grant predefined roles with only the intended
permissions, and protect the administrative database credential. The exact minimum permissions per engine
remain tracked in the v1.0 roadmap.

Grant reasons never enter SQL. Validated roles are quoted as engine-specific identifiers, and retries are
idempotent. Owned database objects can delay removal; the operator disables the account, reports the condition
and retries cleanup without destroying unrelated objects.

## Operational troubleshooting

| Symptom | Check |
| --- | --- |
| Dashboard sign-in unavailable | OIDC issuer, client ID, redirect URI, Kubernetes JWT mapping and origin configuration |
| Approval denied | Actor identity, policy approver list, requested duration and current resource version |
| Grant stays pending | Operator logs, webhook CA, database TLS, admin Secret and existing policy role |
| Credential reference remains | Account is being cleaned up; inspect operator health and owned database objects |
| Audit empty or notifications delayed | Dedicated PostgreSQL connectivity, Flyway, delivery retry state and SMTP/webhook settings |

The operator's API verification limits default to 120 requests per peer and 1,200 per replica per minute.
Use `GRANTLAPSE_AUTH_PEER_LIMIT` and `GRANTLAPSE_AUTH_TOTAL_LIMIT` to adjust them. Dashboard limits are
configured through the chart's `web.peerLimit` and `web.totalLimit` values.

## Upgrades and removal

The chart keeps its generated admission CA on upgrades. Upgrade CRDs explicitly when their schemas change.
Back up the audit database using your normal PostgreSQL procedures and retain the namespace's admission TLS
material.

Before uninstalling, stop submissions and delete all AccessRequests, waiting for their finalizers to finish.
The chart refuses uninstall while requests remain. Confirm that temporary database accounts have been removed
before deleting the namespace; the CRDs are retained for other releases.

Review the source [security model](https://github.com/ahmershahdev/grantlapse/blob/main/docs/threat-model.md)
for individual threats and executable tests. Report security issues through
[SECURITY.md](https://github.com/ahmershahdev/grantlapse/blob/main/SECURITY.md).


## Database administrator privileges

Use the [engine-specific minimum permissions guide](https://github.com/ahmershahdev/grantlapse/blob/main/docs/database-permissions.md)
to configure the dedicated accounts. The contract tests verify grant provisioning,
restricted SQL operations, session termination and repeated removal under these permissions.
