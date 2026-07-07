# {{PROJECT}} — Development Plan

Rules for this plan (see AGENT_RULES.md):

- Tasks are ordered; agents implement the FIRST unchecked task, one per
  session, and tick its checkbox in the same commit.
- Each task must be small enough for a single coding-agent session and end
  with the test suite passing.
- Early tasks must establish `scripts/deploy.sh` and
  `scripts/acceptance.sh` so every later checkpoint is deployment-testable.

## Tasks

- [ ] 1. Project scaffold: package layout, test runner, and a first
  trivial test that passes.
- [ ] 2. Deployment proof: `scripts/deploy.sh` installs the scaffold on a
  clean machine; `scripts/acceptance.sh` verifies it runs.
- [ ] 3. ...
