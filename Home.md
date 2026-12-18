<p align="center"><img src="https://raw.githubusercontent.com/ahmershahdev/grantlapse/main/web/logo.svg" width="112" height="112" alt="GrantLapse logo"></p>
<h1 align="center">GrantLapse documentation</h1>
<p align="center">Temporary database access with a defined end time.</p>

[Website](https://grantlapse.ahmershah.dev) · [Source code](https://github.com/ahmershahdev/grantlapse) ·
[Helm on Artifact Hub](https://artifacthub.io/packages/helm/grantlapse/grantlapse) ? [OLM on Artifact Hub](https://artifacthub.io/packages/olm/grantlapse-olm/grantlapse) · [v1.0.1 stable release](https://github.com/ahmershahdev/grantlapse/releases/tag/v1.0.1)

GrantLapse is a namespaced Kubernetes operator for just-in-time database access. It gives each approved
request a distinct database login, tracks its state, and automatically removes access when the grant expires
or is revoked.

## Quick navigation

| Guide | What it covers |
| --- | --- |
| [Installation and configuration](https://github.com/ahmershahdev/grantlapse/wiki/Installation-and-configuration) | Helm, Kubernetes resources, OIDC and TLS |
| [Access workflow](https://github.com/ahmershahdev/grantlapse/wiki/Access-workflow) | Request creation, independent approval, credentials and expiry |
| [Architecture and data model](https://github.com/ahmershahdev/grantlapse/wiki/Architecture-and-data-model) | Components, CRD relationship, state machine and audit ERD |
| [Audit and notifications](https://github.com/ahmershahdev/grantlapse/wiki/Audit-and-notifications) | Ledger, filters, webhooks, email and metrics |
| [Security and operations](https://github.com/ahmershahdev/grantlapse/wiki/Security-and-operations) | Engine behavior, authorization, troubleshooting and removal |
| [Development and releases](https://github.com/ahmershahdev/grantlapse/wiki/Development-and-releases) | Technology stack, tests, publishing and roadmap |

## Screenshots

The authenticated dashboard and audit examples use synthetic test identities and records.

| Project overview | Resource guide |
| :---: | :---: |
| ![Homepage](https://raw.githubusercontent.com/ahmershahdev/grantlapse/main/docs/screenshots/overview.png) | ![Resource guide](https://raw.githubusercontent.com/ahmershahdev/grantlapse/main/docs/screenshots/resource-guide.png) |
| **Access workspace** | **Audit and approvals** |
| ![Dashboard](https://raw.githubusercontent.com/ahmershahdev/grantlapse/main/docs/screenshots/dashboard.png) | ![Audit history](https://raw.githubusercontent.com/ahmershahdev/grantlapse/main/docs/screenshots/audit-history.png) |

## Release status

Version 1.0.1 is a stable public release. The three engine adapters, dashboard, OIDC, audit and notifications, Helm
packaging, and signed AMD64/ARM64 images are implemented and tested. Real database access requires a
configured Kubernetes installation, an identity provider, database endpoints and credentials.

[View the project roadmap](https://github.com/ahmershahdev/grantlapse/blob/main/docs/roadmap.md).

## Portfolio and engineering notes

- [Portfolio project page](https://ahmershah.dev/projects/grantlapse)
- [Narrated walkthrough](https://ahmershah.dev/projects/grantlapse/walkthrough-720.mp4)
- [Case study](https://ahmershah.dev/blogs/grantlapse-case-study-temporary-database-access)
- [Technical article](https://ahmershah.dev/blogs/database-password-expiry-is-only-the-start)

Version 1.0.1 is the final release. The project and published packages are retained for reference, with no active maintenance or planned future release.

Source mirrors: [GitLab](https://gitlab.com/ahmershahdev/grantlapse) | [Bitbucket](https://bitbucket.org/ahmershahdev/grantlapse) | [Codeberg](https://codeberg.org/ahmershahdev/grantlapse).
