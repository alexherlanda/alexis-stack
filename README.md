# astack

My personal stack of skills for Claude Code.

## Install

```
/plugin marketplace add alexherlanda/astack
/plugin install astack@astack
```

Skills show up as `/astack:<name>`. To get changes without updating by hand, turn on auto-update in `/plugin` > Marketplaces.

## Configure a project

Skills work without configuration. To change a convention in a project, declare it in `docs/agents/conventions.md`:

```markdown
# Conventions

| Convention | Value |
|---|---|
| PR template | `docs/pr-template.md` |
```

There is one row per convention, and paths start at the repo root. Anything not listed uses its default.

| Convention | Value | Default |
|---|---|---|
| `PR template` | Path to the template | The repo's standard GitHub or GitLab template; if there is none, the `pr` skill's own |

`pr` keeps the project template's sections and adds `Merge Danger` when none covers it.

Link the table from the project's `CLAUDE.md` or `AGENTS.md`:

```markdown
## Agent skills

### Conventions

What this project declares for the skills. See `docs/agents/conventions.md`.
```

## Evals

```
claude plugin eval . --scaffold --ablation none --no-publish --tag pr
```

They spend your account's tokens; `--tag` limits the run to one skill. `--scaffold` copies in each case's example project.

## Origin

Each skill's origin is in [UPSTREAM.md](UPSTREAM.md) and the licenses are in [licenses/](licenses/).
