# Installation and configuration

## Prerequisites

- Kubernetes 1.34 or newer and Helm, with permission to install CRDs and a cluster-scoped admission webhook.
- A supported PostgreSQL, MySQL or SQL Server endpoint with TLS and a predefined, restricted database role.
- A Kubernetes Secret containing the database admin credential in the release namespace.
- An OpenID Connect provider configured for Kubernetes authentication when using the dashboard.

## Install the signed OCI chart

The [Artifact Hub package](https://artifacthub.io/packages/helm/grantlapse/grantlapse) is signed and published by a verified maintainer.
Chart version 1.0.1 installs the stable application.

```bash
helm upgrade --install grantlapse oci://ghcr.io/ahmershahdev/charts/grantlapse \
  --version 1.0.1 \
  --namespace grantlapse --create-namespace --wait --timeout 15m
```

Verify the deployments with `kubectl -n grantlapse get deployments,pods`. The published chart pins the signed
public image digests. The [release](https://github.com/ahmershahdev/grantlapse/releases/tag/v1.0.1) also
contains offline image archives and signed checksums. For an air-gapped installation, use the documented image
overrides and load the appropriate platform archives into the cluster.

See the [Helm chart
reference](https://github.com/ahmershahdev/grantlapse/blob/main/charts/grantlapse/README.md) for values,
signature verification, and the offline installation procedure.

## Install the OLM operator

The [signed OLM bundle](https://github.com/ahmershahdev/grantlapse/blob/main/olm/README.md)
supports own-namespace installation with the Operator Lifecycle Manager. It is listed on [Artifact Hub](https://artifacthub.io/packages/olm/grantlapse-olm/grantlapse) with verified publisher status. It uses
the same fail-closed admission webhook and scoped permissions as the Helm deployment.

For database setup, follow the [minimum administrator permissions](https://github.com/ahmershahdev/grantlapse/blob/main/docs/database-permissions.md)
for PostgreSQL, MySQL and SQL Server.

## Configure the dashboard

Register a public OAuth authorization-code client with PKCE, and configure the Kubernetes API server to
authenticate ID tokens from the issuer. Map the JWT username claim to the identities used in policies. The
token audience must match the operator audience. Example values for a dedicated installation, using
illustrative hostnames:

```yaml
operator:
  audience: grantlapse-dashboard
web:
  origin: https://access.example.test
  oidcAuthority: https://identity.example.test
  oidcClientId: grantlapse-dashboard
  ingress:
    enabled: true
    host: access.example.test
    tlsSecret: grantlapse-ingress-tls
```

Register `https://access.example.test/dashboard/` as the redirect URI. The chart exposes the operator through
an internal HTTPS Service and mounts its public CA into the dashboard. The default serving certificate is
generated at installation and retained on upgrade. For managed rotation use `tls.existingSecret` with the
serving key, certificate and CA, plus the base64 CA in `tls.caBundle`. Set `web.enabled=false` for a headless
installation.

The public project website is a separately hosted documentation site and dashboard shell. Run your own
configured operator and dashboard in a trusted namespace to manage real access.

## Register a database and policy

The following is an illustrative PostgreSQL configuration. Create the referenced Secret separately using your
Kubernetes secret-management process, configure the TLS truststore if needed, and replace the example values
with your own endpoint and identities.

```yaml
apiVersion: grantlapse.ahmershah.dev/v1alpha1
kind: DatabaseServer
metadata:
  name: reports
  namespace: grantlapse
spec:
  engine: PostgreSQL
  host: postgres.example.test
  port: 5432
  database: reports
  adminSecretRef: reports-admin
---
apiVersion: grantlapse.ahmershah.dev/v1alpha1
kind: AccessPolicy
metadata:
  name: reporting-reader
  namespace: grantlapse
spec:
  serverRef: reports
  role: reporting_reader
  maxDurationMinutes: 60
  requesters: [alice@example.test]
  approvers: [bob@example.test]
```

The admin Secret requires `username` and `password` keys. The role must already exist with the intended
permissions. Apply the resources as a namespace administrator. The chart creates a `grantlapse-requester` Role
for request creation, which can be bound to approved requesters.

```bash
kubectl -n grantlapse create rolebinding reporting-requester \
  --role=grantlapse-requester --user=alice@example.test
```

Use the operator's existing configuration Secret for environment variables that configure the audit database,
notification destinations and limits. For private CA trust, `operator.trustSecret` references a Secret
containing `trust.p12` with public certificates and the standard truststore password `changeit`.

Continue to the [access workflow](https://github.com/ahmershahdev/grantlapse/wiki/Access-workflow) and [audit
configuration](https://github.com/ahmershahdev/grantlapse/wiki/Audit-and-notifications).

## Manual operator startup

The Helm chart is the recommended installation path. To work on the controller directly, build with `./mvnw
verify` and run `java -jar operator/target/quarkus-app/quarkus-run.jar` using the intended Kubernetes context
and namespace. Install the CRDs with `kubectl apply -f operator/src/main/resources/crd`. CRDs alone only
register the resource types.

For the admission webhook, configure the operator's HTTPS certificate, expose a Service on port 443 and
register its CA with:

```bash
python scripts/render-admission.py NAMESPACE SERVICE < ca.crt | kubectl apply -f -
```

Set `GRANTLAPSE_AUTH_OPERATOR_IDENTITY` if using a different operator service account identity. Bind the
TokenReview ClusterRole from `operator/src/main/resources/rbac/decision-authenticator.yaml` to that service
account and grant the namespace-scoped permissions described by the chart's RBAC template. Reserve writes to
policy, database server, request status, Secrets and finalizer metadata for trusted administrators and
controllers.
