# Development and releases

## Technology stack

| Component | Technology |
| --- | --- |
| JVM | Java 21, Maven, Quarkus 4, Quarkus Operator SDK |
| Database | JDBC adapters, PostgreSQL, MySQL, SQL Server, Flyway |
| Web | Angular 22, TypeScript 6, Node.js 24, OIDC/PKCE |
| Quality | JUnit, Testcontainers, kind, Playwright, axe-core, SonarCloud |
| Distribution | Helm, Docker/OCI, GitHub Actions, Sigstore, Cloudflare Workers |

## Build and test locally

Use Java 21, Docker, Node 24.15 or a later Node 24 LTS release, and Maven Wrapper.

```bash
./mvnw verify
cd web
npm ci
npm run lint
npm test
npm run build:dashboard
npm start
```

The public guide is served at `http://127.0.0.1:4173`. The Angular workspace is under `/dashboard/`; set
`OIDC_AUTHORITY`, `OIDC_CLIENT_ID` and `OPERATOR_ORIGIN` at runtime for an authenticated installation. The
configured HTTPS operator must present a trusted certificate, and `NODE_EXTRA_CA_CERTS` may supply its private
CA. Run `npm run test:browser` after installing the supported Chromium fixture.

The PostgreSQL and MySQL Testcontainers suites run by default. SQL Server Developer tests require acceptance
of Microsoft's container license and the environment variable `GRANTLAPSE_SQLSERVER_EULA=Y`. CI checks all of
the supported engine versions listed in [Security and
operations](https://github.com/ahmershahdev/grantlapse/wiki/Security-and-operations).

For a disposable kind environment, use the scripts in `scripts/` to verify CRD constraints, authentic
admission, approval, restart cleanup, early revocation, and Helm installation. The chart test uses built
operator and dashboard images.

## Public guide deployment

The guide is hosted on Cloudflare Workers at https://grantlapse.ahmershah.dev. From `web/` run `npm ci`, `npm
run build:worker` and run `npx wrangler@4.175.0 deploy` with an authorized maintainer account (the tested
Wrangler version). The Worker serves the public guide, dashboard bundle, crawler files and offline fallback.

## Releases and provenance

Update the README and machine-readable documentation when the release or capabilities change. Run
`npm run docs:llms` in `web/` to regenerate the repository crawler files.

The publishing workflow on main builds operator and dashboard images for Linux AMD64 and ARM64. It attaches
SPDX SBOMs and SLSA build provenance, verifies keyless Sigstore signatures, pins image digests in the Helm
chart, and publishes signed SHA-256 checksums and offline image archives.

For a new application release, update the chart version, appVersion and image tags, merge through a pull request, verify CI, and have
an administrator create the protected version tag at that main commit. Dispatch the [Publish release
workflow](https://github.com/ahmershahdev/grantlapse/actions/workflows/publish.yml) from main. The workflow
checks the tag and refuses an existing release.

## Roadmap and Artifact Hub

[View releases](https://github.com/ahmershahdev/grantlapse/releases) and the [project
roadmap](https://github.com/ahmershahdev/grantlapse/blob/main/docs/roadmap.md).

The published OCI chart (1.0.1, application v1.0.1) includes the license, changelog, screenshots, and installation
instructions. The [Publish Helm chart workflow](https://github.com/ahmershahdev/grantlapse/actions/workflows/publish-helm.yml)
verifies the application images, signs the OCI chart and verifies its signature before promoting the version tag.
See the [chart reference](https://github.com/ahmershahdev/grantlapse/blob/main/charts/grantlapse/README.md)
for the install command and Cosign verification. Chart-only updates increment the chart version and preserve
the verified application version and image digests.

The [Artifact Hub package](https://artifacthub.io/packages/helm/grantlapse/grantlapse) is publicly indexed with
verified publisher status and a Cosign signature. The [Official status request](https://github.com/artifacthub/hub/issues/5003)
tracks the manual review. The [OLM package](https://artifacthub.io/packages/olm/grantlapse-olm/grantlapse) is also
publicly listed. The combined demo, database permissions documentation and v1.0 release are complete.
Version 1.0.1 is the final release; there is no active development or security maintenance.

Use the [contribution rules](https://github.com/ahmershahdev/grantlapse/blob/main/CONTRIBUTING.md) for pull
requests. The code is licensed under
[Apache-2.0](https://github.com/ahmershahdev/grantlapse/blob/main/LICENSE).


## Combined three-engine demo

The [kind demo](https://github.com/ahmershahdev/grantlapse/blob/main/docs/demo.md) runs all three database
engines over TLS and exercises five independent Docker clients. It verifies
request retries, concurrent approvals, credential isolation, read-only SQL,
early revocation, expiry, emergency access, denial, audit export and 100
concurrent reads. GitHub Actions runs the same scenario.
