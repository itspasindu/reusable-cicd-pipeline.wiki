# Full-Stack Architecture

## Runtime

`Browser → web (non-root nginx) → Node.js API → PostgreSQL`

- Port 4173 exposes only the web service.
- nginx serves React and proxies `/api/*`.
- API and PostgreSQL use the private Compose backend network.
- PostgreSQL data persists in the `postgres-data` volume.

## CI

| Reusable workflow | Responsibility |
| --- | --- |
| `reusable-test.yml` | web/API quality, PostgreSQL integration, full-stack Playwright |
| `reusable-security.yml` | dependency, secret, CodeQL, and Trivy scans |
| `reusable-docker.yml` | CalVer web/API images, SBOM, provenance, digest metadata |

## CD

`cd.yml` downloads `release-bundle`, invokes `reusable-deploy.yml`, and invokes
`reusable-rollback.yml` if deployment fails. Deployment uses immutable image digests.
Database migrations are forward-only and PostgreSQL data is not rolled back.
