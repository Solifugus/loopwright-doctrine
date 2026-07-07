# Engineering Principles

These principles govern every project built under Loopwright. They are not
aspirations; they are constraints. When a decision is unclear, the principle
wins over convenience.

1. **Prefer simplicity and boring dependencies.** Choose the smallest tool
   that solves the problem. A dependency must earn its place; the standard
   library wins ties.
2. **Be explicit; minimize magic.** Configuration over convention when the
   convention would be surprising. No hidden side effects. Code a stranger
   can follow beats code that is clever.
3. **Automate everything repeatable.** If a step will happen twice, script
   it. Manual steps are defects in waiting.
4. **Make failures visible.** Fail loudly and early with messages that say
   what went wrong and where. Never swallow an error to keep a run green.
5. **Document reality, not aspiration.** Docs describe what the code does
   today. A wrong document is worse than no document.
6. **Favor reversibility.** Prefer changes that are easy to undo: small
   commits, feature flags over rewrites, migrations with down-paths.
7. **Deployment must be reproducible.** A clean machine plus the repo plus
   `scripts/deploy.sh` yields a working product — no undocumented manual
   steps, ever. `scripts/acceptance.sh` proves it.
8. **Tests accompany logic.** Any change with behavior gets a test that
   fails without the change. The suite must pass before every commit.
