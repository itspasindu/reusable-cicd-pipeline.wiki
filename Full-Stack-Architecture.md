# Pipeline architecture

## Runtime

`Client → web service → API service → database`

- Port 4173 exposes only the web service.
- The web container serves the application and proxies `/api/*`.
- The API and the database use localhost. PostgreSQL is already installed on the server.
- Database data persists in the existing PostgreSQL data directory.

## CI

| Reusable workflow | Responsibility |
| --- | --- |
| `reusable-test.yml` | web and API quality, database integration, browser end-to-end tests |
| `reusable-security.yml` | dependency, secret, CodeQL, and Trivy scans |
| `reusable-docker.yml` | CalVer web and API images, SBOM, provenance, digest metadata |

## CD

`cd.yml` downloads `release-bundle`, invokes `reusable-deploy.yml`, and invokes
`reusable-rollback.yml` if deployment fails. Deployment uses immutable image digests.
Database migrations are forward-only and database data is not rolled back.
