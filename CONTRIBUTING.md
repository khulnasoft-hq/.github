# Contributing to KhulnaSoft

Thank you for your interest in contributing to KhulnaSoft, Ltd projects. This document describes how we review, test, and merge contributions.

## Getting started

1. **Find an issue** — check [open issues](https://github.com/khulnasoft-hq/issues) or open one to discuss your idea first.
2. **Fork & branch** — branch names should follow `type/short-description` (e.g. `fix/login-redirect`, `feat/sdk-retry`).
3. **Keep changes focused** — one logical change per pull request.

## Commit & PR conventions

- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) — `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
- **PR title:** same convention as commits.
- **PR description:** explain *why*, link the related issue (`Closes #123`), and include test evidence.

## Code standards

- Follow the existing style of the repository (lint/format configs are authoritative).
- All CI checks must pass before review.
- New features require tests; bug fixes require a regression test where practical.
- Public APIs require documentation updates.

## Review process

- Every PR requires **at least one approving review** from a maintainer.
- Maintainers may request changes; address all review threads before re-requesting review.
- Stale PRs (no activity for 90 days) may be closed with a polite notice.

## Community standards

Participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By contributing, you agree to uphold it.

## Security

Please do **not** open public issues for security vulnerabilities — see [SECURITY.md](SECURITY.md) for responsible disclosure.
