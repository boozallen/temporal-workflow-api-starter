# Contributing to Temporal Workflow API Starter

Thank you for your interest in contributing! This guide covers how to get started,
submit changes, and what to expect during review.

Note what this repository is: a fork-and-customize template. Most people who use it
should **fork it and change whatever they like in their own fork** — no contribution
back is expected or needed. Contribute here when the template itself is wrong or could
serve every fork better: a broken command, a stale doc, a pattern worth demonstrating.
Domain-specific endpoints and business logic belong in your fork, not here.

## Code of Conduct

All participants are expected to treat others with respect and professionalism.
Harassment or abusive behavior will not be tolerated.

## Getting Started

### Fork and Clone

1. Fork this repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/<your-username>/temporal-workflow-api-starter.git
   cd temporal-workflow-api-starter
   ```
3. Add the upstream remote:
   ```bash
   git remote add upstream https://github.com/boozallen/temporal-workflow-api-starter.git
   ```

### Development Setup

This is a Python project managed with [uv](https://docs.astral.sh/uv/) and
[just](https://github.com/casey/just). You need Python 3.15 — [`pyproject.toml`](pyproject.toml) requires
`>=3.15,<3.16`, and there is no `.python-version` file, so make sure the interpreter uv
picks satisfies that.

```bash
cp env.template .env
just setup          # uv sync --group dev --group test, then uv lock
just check          # verify the setup
```

The `foundry-*` dependencies install from their public GitHub release wheels, which
`[tool.uv.sources]` in `pyproject.toml` names, so `just setup` needs no extra package index.

Running the API against a local Temporal server additionally needs the
[Temporal CLI](https://docs.temporal.io/cli), and Docker with Compose if you run the API
in a container:

Start the Temporal dev server in its own terminal. It runs in the foreground until you
stop it with Ctrl+C:

```bash
temporal server start-dev   # Temporal dev server on localhost:7233
```

Then start the API from a second terminal:

```bash
just dev                    # API with autoreload on http://localhost:8000, no Docker
just up                     # or: API container (expects Temporal on localhost:7233)
just logs                   # follow container output
```

This repository serves the HTTP API only. To execute workflows, run a worker built from
`temporal-workflow-worker-starter` against the same Temporal server.

### Common Commands

| Command | Description |
|---------|-------------|
| `just sync` | Install dependencies only (no `.env` or lockfile work) |
| `just setup` | `sync` plus local env prep — creates `.env` from [`env.template`](env.template), runs `uv lock` |
| `just lint` | Ruff lint plus the bandit command-injection sink set (`B602,B603,B605,B607`) |
| `just lint-fix` | Auto-fix ruff lint findings |
| `just format` / `just format-fix` | Check / apply formatting |
| `just type-check` | basedpyright type checking |
| `just check` | Full gate: `lint` + `format` + `type-check` + `test`. Run before opening a PR |
| `just test` | Both test tiers, with the coverage gate (writes `htmlcov/` via pytest config) |
| `just test-unit` / `just test-integration` | One tier only |
| `just add-package <pkg>` / `just add-dev-package <pkg>` | Add a dependency and relock |
| `just dev` / `just run` | Run the API locally with autoreload, no Docker (alias) |
| `just up` / `just down` (aliases: `start` / `stop`) | Start / stop the API container |
| `just logs [service]` / `just status` / `just reset` | Local container lifecycle |
| `just build` | Build the API Docker image |
| `just clean` / `just clean-all` | Remove build artifacts and caches / plus this project's Docker containers and volumes |

`just --list` shows the full recipe surface.

Since this template ships no CI workflows, these recipes are the verification gates.
Run `just check` locally before opening a PR — nothing else will run it for you.

### Testing Conventions

- New tests go in [`tests/unit/`](tests/unit/) unless they need external services, a running
  Temporal server, or a subprocess such as `uv`, in which case they go in
  [`tests/integration/`](tests/integration/). The recipes select a tier by **directory**, so
  the directory, not a marker, decides where a test runs.
- `just test` enforces the coverage floor set in `pyproject.toml` (`--cov-fail-under`).
  `just test-integration` runs without coverage, and treats "no tests collected" (pytest
  exit code 5) as success.
- `just check` does not call `sync` — `uv run` auto-syncs on every invocation, so a cold
  clone can run it directly.
- `--strict-markers` is on, so a new marker has to be registered before use; run
  `pytest --markers` to see the current set.
- `just lint` runs ruff plus the narrow bandit command-injection sink set
  (`B602,B603,B605,B607`), so the local gate exercises the same sinks a security review
  will look at.

### Recipe Conventions

These conventions are shared across the sibling repos
(`temporal-workflow-worker-starter`, `strands-base-agent`), so a recipe body reads the same
regardless of which repo you're in:

- Every recipe invokes its tool as plain `uv run <tool> ...`, with no `--group` flag and no
  `python -m` wrapper
- `just clean` removes `build/`, `dist/`, `htmlcov/`, `*.egg-info/`, `.pytest_cache/`,
  `.ruff_cache/`, `.coverage`, `__pycache__/`, and `*.pyc`, then prints
  `Cleaned build artifacts`. It skips `.venv/` so a clean does not invalidate the
  environment, and never touches Docker, so it works with no daemon running
- Container recipes use one naming set: `up`/`down` with `start`/`stop` as aliases,
  `logs [service]`, `status`, `build`, `reset` (down + clean + setup), and `clean-all`
  (clean + `docker compose down -v --remove-orphans`). `clean-all` is scoped to this
  project's compose file — it does not prune the Docker host, so it cannot disturb
  unrelated services
- The local, non-Docker run recipe is `just dev` in every repo, with `just run` as an alias

## Making Changes

### Branch Workflow

1. Sync your fork with upstream:
   ```bash
   git fetch upstream
   git checkout develop
   git merge upstream/develop
   ```
2. Create a feature branch from `develop`:
   ```bash
   git checkout -b feature/your-change
   ```
3. Make your changes, keeping commits focused (one logical change per commit)
4. Push to your fork:
   ```bash
   git push origin feature/your-change
   ```

### Branch Naming

- `feature/<short-description>` for new features
- `fix/<short-description>` for bug fixes
- `docs/<short-description>` for documentation-only changes

### PR Conventions

- All PRs target the `develop` branch
- Keep changes focused and small
- Include a clear description of what changed and why
- Reference any related issues
- Add or update tests for behavioral changes
- Update docs when behavior or interfaces change
- Keep template code generic — placeholder names like `MyWorkflow` are deliberate and
  match the worker starter, and a change that hardcodes one domain's endpoints or
  workflow names makes the template worse for everyone else
- Ensure all checks pass before requesting review

## Submitting a Pull Request

1. Open a pull request from your fork's branch to `upstream/develop`
2. Fill out the PR template checklist
3. A maintainer will review your PR — only designated maintainers have merge rights

### What to Expect

- Maintainers review all PRs before merging (role-based permissions)
- You may be asked to make changes; push additional commits to your branch
- Once approved, a maintainer will merge your PR
- External contributors do not have direct push or merge access

## Review and Merge Process

This project uses a maintainer-controlled merge model. The ruleset on `develop` enforces
the following:

- Only maintainers with write access can merge pull requests
- At least one approving review is required
- Stale approvals are dismissed when new commits are pushed
- Force pushes and branch deletion are blocked

## Reporting Security Issues

**Do not report security vulnerabilities through public GitHub issues.**

See [SECURITY.md](SECURITY.md) for instructions on reporting vulnerabilities privately.

## Questions

Open an issue or start a discussion for help with contributions or with adapting the
template to your use case.

## License

By contributing, you agree that your contributions will be licensed under the same
license as this project. See [LICENSE](LICENSE) for details.
