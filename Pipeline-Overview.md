# Pipeline Overview

This wiki documents the CI/CD pipeline that runs on every pull request and every merge to `main`.

## Triggers

| Event | What runs |
| --- | --- |
| Pull request → `main` | Quality, security, unit tests, build, E2E |
| Push → `main` | Full pipeline + staging deploy + wiki report + failure tickets |
| Manual (`workflow_dispatch`) | Same as push to `main` |

## Stages

| # | Stage | Purpose |
| --- | --- | --- |
| 1 | Code Quality | ESLint, Prettier, TypeScript |
| 2 | Security Analysis | npm audit, TruffleHog, CodeQL, Trivy |
| 2.5 | Await Fix Decision | Early ticket when quality/security fails on `main` |
| 3 | Unit Tests | Vitest with coverage artifact |
| 4 | Build | Production `dist/`, SBOM, signed bundle, attestation |
| 5 | E2E Tests | Playwright on downloaded `build-artifact` (5 browsers) |
| 6 | Docker | Build & push image to GHCR (`:<sha>`, `:staging`) |
| 7 | Deploy Staging | SSH, `docker pull`, health + smoke tests |
| 8 | Failure Ticket | GitHub Issue when any required stage fails |
| 9 | Wiki Report | Per-run report (always on `main` push) |

## Key principles

- **Build once** — E2E and deploy consume the same `dist/` artifact.
- **Least privilege** — default `contents: read`; elevated only where needed.
- **No silent dependency changes** — CI never runs `npm audit fix`.
- **Pinned Actions** — workflow uses full commit SHAs.

See also: [Artifact Reference](Artifact-Reference) · [Troubleshooting](Troubleshooting) · [Pipeline Reports](Pipeline-Reports)
