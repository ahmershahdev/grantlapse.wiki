# Audit and notifications

## Audit storage

Create a dedicated PostgreSQL database and configure the operator with the Secret referenced by
`operator.configurationSecret` in the Helm chart. The keys correspond to runtime environment variable names.

| Variable | Purpose |
| --- | --- |
| `QUARKUS_DATASOURCE__AUDIT__JDBC_URL` | TLS-verified PostgreSQL JDBC URL |
| `QUARKUS_DATASOURCE__AUDIT__USERNAME` | Audit database user |
| `QUARKUS_DATASOURCE__AUDIT__PASSWORD` | Audit database credential |

Flyway creates the append-only ledger and notification outbox. Kubernetes lifecycle history is projected into
the ledger every ten seconds. The database trigger rejects UPDATE, DELETE and TRUNCATE of ledger rows. The
request finalizer prevents deletion before its audit history is persisted when audit storage is enabled.

The dashboard supports filters by phase, request name, and time. Requesters and actors see their authorized
entries; configured administrators can review records in the namespace. `GET /v1/audit` accepts `phase`,
`request`, `after`, `before` and `format=csv`. CSV export escapes spreadsheet formula prefixes.

## Notifications

With audit storage enabled, configure one or both delivery channels:

| Variable | Purpose |
| --- | --- |
| `GRANTLAPSE_NOTIFICATIONS_WEBHOOK_URL` | HTTPS destination |
| `GRANTLAPSE_NOTIFICATIONS_WEBHOOK_SECRET` | HMAC secret of at least 32 characters |
| `GRANTLAPSE_NOTIFICATIONS_EMAIL` | Email recipient |
| `QUARKUS_MAILER_HOST`, `QUARKUS_MAILER_PORT` | SMTP endpoint |
| `QUARKUS_MAILER_FROM`, `QUARKUS_MAILER_USERNAME`, `QUARKUS_MAILER_PASSWORD` | Sender and SMTP authentication |

Keep these values in a Kubernetes Secret. SMTP uses required STARTTLS by default. Webhooks send JSON with
`X-GrantLapse-Event`, `X-GrantLapse-Timestamp` and `X-GrantLapse-Signature` headers. The signature is
lowercase hex HMAC-SHA256 over the UTF-8 string `event_id.timestamp.raw_json_body` using the shared secret.
Verify it in constant time following the [notification
implementation](https://github.com/ahmershahdev/grantlapse/blob/main/operator/src/main/java/dev/ahmershah/grantlapse/operator/NotificationSettings.java),
reject invalid or stale deliveries, and deduplicate by event UUID.

Delivery is queued transactionally with the audit record. Concurrent workers claim deliveries using database
leasing and skipped locked rows. Retries are bounded to eight attempts. Emails and webhook payloads do not
include database passwords.

## Metrics and alerting

Scrape `/q/metrics` on the operator's private management port 9000. The [Prometheus alert
rules](https://github.com/ahmershahdev/grantlapse/blob/main/docs/alerts.yml) detect failed removals, delayed
cleanup and overdue access.

Monitor operator availability, failed notification deliveries, audit database health and outstanding
credential references. Keep metrics on an internal network and avoid logging authorization headers or Secret
payloads.
