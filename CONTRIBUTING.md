# Contributing

## Branches

- `main` is the only long-lived branch.
- Work in a branch named `<type>/<short-description>`, where `<type>` is one of `feat`, `fix`,
  `docs`, `chore`, `refactor`.
- Do not force-push a branch that has an open pull request.

## Commits

One logical change per commit. The subject line is imperative and under 72 characters:

```
feat: add retry to the report exporter
fix: stop the scheduler from running twice at midnight
```

## Pull requests

- Open a pull request against `main`. Do not merge your own unreviewed change.
- Describe what changed and how it was checked. Fill in the pull request template.
- Keep a pull request to one concern. Split unrelated changes.
- A pull request that changes behaviour should add or update a test that fails without it.

## Issues

Use the issue templates. A bug report needs the steps to reproduce and the version you ran;
without those it cannot be fixed.

## Security

See [SECURITY.md](SECURITY.md). Never open a public issue or pull request for a vulnerability.
Never commit a secret — a token, a private key, a password, a connection string. If one is
committed by accident, treat it as compromised and rotate it immediately.
