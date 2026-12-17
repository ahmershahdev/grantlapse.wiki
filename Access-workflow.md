# Access workflow

GrantLapse enforces independent approval using authenticated Kubernetes identities. A submitted request is
bound to the policy and its database server. Each successful grant receives its own login and owned credential
Secret.

## 1. Request and confirm

Use the authenticated dashboard to choose an allowed policy, set the duration, and explain the business
reason. Alternatively, create an AccessRequest using a Kubernetes identity that has permission to create
requests in that namespace.

```yaml
apiVersion: grantlapse.ahmershah.dev/v1alpha1
kind: AccessRequest
metadata:
  name: quarterly-review
  namespace: grantlapse
spec:
  policyRef: reporting-reader
  durationMinutes: 60
  reason: Verify the quarterly report
```

The fail-closed admission webhook stamps the authenticated requester and makes the specification immutable.
The requester confirms the request with their own audience-bound token before review. Emergency requests also
require a reason and independent review; confirmation emits a Kubernetes Warning Event.

## 2. Approve independently

An approver included in the policy uses their own token to approve or deny the request. The API verifies the
TokenReview audience and identity, request UID, resource version, policy version and applicable role.
Self-approval is rejected. A stale decision returns HTTP 409, and the dashboard can refresh the request.

## 3. Use the temporary grant

The reconciler provisions a temporary database login with the pre-existing role defined in the policy. It
writes an immutable, request-owned Secret and transitions the grant to Active. The dashboard can reveal
credentials only to the matching authenticated owner of an active grant. Credentials hide automatically after
30 seconds, expiry or sign-out.

## 4. Revoke or expire

The requester, an authorized approver or a configured administrator can revoke a grant early. At expiry the
operator disables the login, closes sessions and removes the login and credential Secret. PostgreSQL also
enforces native password expiry. The reconciler retries unfinished cleanup and sweeps overdue requests after
starting.

## API reference

All operator endpoints require HTTPS. Dashboard actions use explicit bearer authentication. Requests and
responses are filtered through the same identity and policy constraints.

| Method and route | Purpose |
| --- | --- |
| `GET /v1/dashboard` | List the actor's available policies and requests |
| `POST /v1/dashboard/requests` | Submit with the requester's token |
| `POST /v1/requests/NAME/decision` | Confirm, approve, deny or revoke |
| `GET /v1/requests/NAME/credential?uid=UID` | Retrieve an active grant's credentials as its owner |
| `GET /v1/audit` | Filter and export authorized audit rows |

A submission POST accepts a UUID `id`, policy name `policy`, `durationMinutes`, `reason` and optional boolean
`emergency`. Reusing the UUID makes an identical request idempotent.

Decision POSTs include the request's current `uid`, `resourceVersion` and `action` as JSON. Select the
appropriate action from the dashboard, or send an authenticated API request with the refreshed resource
version. Avoid storing bearer tokens or credentials in scripts and logs.

Read the [security model](https://github.com/ahmershahdev/grantlapse/blob/main/docs/threat-model.md) and
[state machine](https://github.com/ahmershahdev/grantlapse/wiki/Architecture-and-data-model).
