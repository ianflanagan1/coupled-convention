# coupled-convention

The lint and the Claude Code hooks are in coupled (`~/projects/cli/coupled`), which defines the marker and registry format in code. When the format changes, change SKILL.md, this README, and the lint's `core/markers.py`, `core/relations.py`, `core/registry.py` and README together.

## Checks

The git pre-commit hook, `.githooks/pre-commit`, which `task setup` turns on, runs `task pre-commit`. That task refuses to run while the working tree has unstaged changes or untracked files, so commit with `git add -A && git commit -m "…"`. No Claude Code hook checks this project: static-checks leaves alone a project with a `pre-commit` task.

The repository holds only the skill's Markdown, so every task has nothing to run yet; coupled tests the format the skill teaches. Run each as `devbox run -- task <name>`:

| Task | Runs |
|---|---|
| `fix`, `fix:check` | Nothing: there is no fixer |
| `lint` | Nothing: there are no project rules yet |
| `analyze` | Nothing: there is no code to analyze |
| `test:unit` | Nothing: there are no tests |
| `test:all` (alias `test`) | `test:unit` |
| `pre-commit` | Refuses unless everything is staged, then `fix`, `lint`, `analyze`, `test:unit`, then `git add -A`; the hook and `task agent:land` run it |
| `check` | `fix:check`, `lint`, `analyze`, `test:all`; for CI |

Parallel agent sessions each work in a slot of the agent worktree pool (`task agent:start`; see `~/projects/agent-worktrees/README.md`), configured by `.agent-worktrees.toml`. A slot is at `~/agent-worktrees/claude/coupled-convention/slot-NN`, so a path to anything outside the repository must not be relative.

@~/projects/agent-worktrees/AGENT.md
