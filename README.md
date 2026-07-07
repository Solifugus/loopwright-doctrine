# loopwright-doctrine

Shared doctrine for projects managed by [Loopwright](https://github.com/Solifugus/loopwright):

- `PRINCIPLES.md` — engineering principles every managed project follows
- `AGENT_RULES.md` — absolute rules for autonomous worker agents
- `templates/` — starting DESIGN.md / DEVPLAN.md / TESTPLAN.md ({{PROJECT}} is replaced with the project name)

Loopwright's project wizard copies these into every new project repo. Point
`doctrine_dir` in `~/.config/loopwright/config.yaml` at a clone of this repo.
