# Artifact Reference

Artifacts are downloaded from the **Actions** tab on each workflow run.

| Artifact | Retention | Contents | Used by |
| --- | --- | --- | --- |
| `build-artifact` | 14 days | Production `dist/` | E2E job, Docker build |
| `app-dist-<sha>-bundle` | 30 days | Tarball + CycloneDX SBOM + SHA256SUMS | Release audit |
| Build attestation | — | GitHub provenance on tarball | Supply chain |
| `coverage-report` | 7 days | Vitest HTML/LCOV | Coverage review |
| `playwright-report` | 7 days | E2E HTML, traces, screenshots | Flaky test debug |
| GHCR image | Registry | `ghcr.io/<owner>/<repo>:<sha>` | Staging deploy |

## Downloading

1. Open the workflow run on GitHub Actions.
2. Scroll to **Artifacts** at the bottom of the summary.
3. Click the artifact name to download a ZIP.
