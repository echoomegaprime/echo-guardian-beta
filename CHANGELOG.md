# Changelog

All notable changes to this project are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `LICENSE`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`.
- Hosted CI (`.github/workflows/ci.yml`): installs `requirements.txt`, compiles source and
  tests, runs the full `pytest` suite on every push and pull request.
- Issue templates (bug report, feature request) and a pull-request template.
- `pytest` and `httpx` pinned in `requirements.txt` — required by the existing FastAPI
  `TestClient`-based test suite, previously undeclared.

## [2.0.0] — 2026-08-03

### Changed

- Migrated production from the Cloudflare Worker (`src/index.ts`, preserved as historical
  reference) to a FastAPI service (`app.py`) on FORGE, moving state from D1/KV to PostgreSQL
  and replacing the Worker scheduler with systemd timers.
- Closed the original unauthenticated mutation surface; automatic code, deployment, repository,
  creation, and resurrection actions are now approval-gated queue entries.
- Reconciled Guardian schema, isolated the runtime with bind mounts, and adopted a verified
  D1-to-PostgreSQL import path with namespace-safe release evidence.

## [1.0.0] — 2026-03-29

### Added

- Initial release: Echo Guardian Beta, an autonomous AI DevOps watchdog running as a
  Cloudflare Worker with scheduled health, enhancement, audit, and report jobs.
