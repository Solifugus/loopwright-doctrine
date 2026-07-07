# {{PROJECT}} — Test Plan

## Unit and integration tests

What the automated suite covers and how to run it (e.g. `make test`).
Every DEVPLAN task with logic adds to this suite.

## Deployment test (run on a clean VM every cycle)

- `scripts/deploy.sh` — installs the product from a fresh clone with no
  manual steps. Must be idempotent and fail loudly.
- `scripts/acceptance.sh` — exercises the deployed product end-to-end and
  exits non-zero on any failure.

## Acceptance checks

Map each DESIGN.md acceptance criterion to how it is verified:

| Criterion | Verified by |
|-----------|-------------|
| ...       | ...         |
