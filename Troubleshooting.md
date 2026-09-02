# Troubleshooting

Common pipeline failures. For run-specific details, see [[Pipeline-Reports]].

## Quick links

- [GitHub Actions](https://github.com/itspasindu/enterprise-react-cicd-pipeline/actions)
- [Open CI failure issues](https://github.com/itspasindu/enterprise-react-cicd-pipeline/issues?q=is%3Aissue+is%3Aopen+label%3Aci-failure)
- [CI-CD-PIPELINE.md](https://github.com/itspasindu/enterprise-react-cicd-pipeline/blob/main/docs/CI-CD-PIPELINE.md)

## Code quality

```bash
npm ci && npm run lint:fix && npm run format && npx tsc --noEmit
```

## Security

- Upgrade vulnerable packages in a PR (CI never runs `npm audit fix`).
- Rotate secrets if TruffleHog reports verified leaks.
- Review CodeQL and Trivy in the **Security** tab.

## Unit tests

```bash
npm ci && npm run test:coverage
```

## E2E

Download `playwright-report` from the failed run. Run locally:

```bash
npm run build && npx vite preview --port 4173 &
npm run test:e2e
```

## Deploy

| Symptom | Fix |
| --- | --- |
| SSH host key mismatch | Update `STAGING_SSH_KNOWN_HOSTS` |
| Docker permission denied | Add deploy user to `docker` group |
| GHCR pull failed | Set `GHCR_PULL_TOKEN` with `read:packages` |
| Health check timeout | Verify port **4173**; check container / PM2 |

Rollback uses `/opt/enterprise-react-app/previous-image.txt` on the staging host.
