# AGENTS.md

Instructions for AI coding agents working on Autosubmit. Read this before
editing code, tests, or docs. `CONTRIBUTING.md` is the guide for humans and
`.github/workflows/` is the source of truth for CI checks. Link to those files
instead of copying their commands. If a command, path, extra, or workflow
referenced here changes, update this file in the same change.

Autosubmit is a Python workflow manager from the Barcelona Supercomputing
Center. It creates experiment folders, generates job scripts, submits them to
HPC schedulers, tracks job status, and stores metadata in a database.

## Repository map

| Path | Contents |
| --- | --- |
| `autosubmit/` | Package source. `job/`, `platforms/`, `workflow/`, `database/`, `experiment/`, `monitor/` hold the core. |
| `autosubmit/scripts/` | CLI entry points, one per `autosubmit` subcommand. |
| `test/unit/` | Unit tests. `pytest.ini` also collects `autosubmit/` for doctests. |
| `test/integration/` | Integration tests, some need Docker, Slurm, Postgres, or SSH. |
| `test/regression/` | Regression tests, run without marker filters in CI. |
| `docs/source/` | Sphinx documentation in reStructuredText. |
| `scripts/` | Repository maintenance scripts, not the CLI. |
| `VERSION` | Single source of the Autosubmit version. |

## Sources of truth

- `CONTRIBUTING.md` for setup, tests, and the human workflow.
- `.github/workflows/lint.yml` for the required ruff and mypy commands.
- `.github/workflows/ci.yaml` for the test matrix and the docs build.
- `.github/PULL_REQUEST_TEMPLATE.md` for the PR checklist.
- `pyproject.toml` and `pytest.ini` on the target branch for Python version,
  dependencies, ruff version, and pytest markers.
- `docs/source/devguide/` for internal architecture.

## Setup and commands

Create `.venv` and run `pip install -e ".[all]"`. Use the venv binaries
`.venv/bin/python -m pytest`, `.venv/bin/ruff`, and `.venv/bin/mypy`. Read
`pyproject.toml` and `pytest.ini` on the branch you work on.

| Task | Command |
| --- | --- |
| Lint changed Python | `.venv/bin/ruff check <files>` |
| Required types | The six-package mypy job from `.github/workflows/lint.yml` |
| Unit tests | `.venv/bin/python -m pytest test/unit -m "not asprofile and not profile and not profilelong and not benchmark"` |
| Integration | `.venv/bin/python -m pytest test/integration -m "not asprofile and not profile and not profilelong and not benchmark"` |
| Docs | `cd docs && make xml_coverage` when docstrings, CLI help, or examples change |
| Dead code | `.venv/bin/vulture autosubmit` after a refactor or review feedback (install with `pip install -e ".[deadcode]"`) |

Do not override `pytest.ini` `addopts`. Do not widen `[tool.ruff.lint] ignore`.

## Tests and Docker

- Tests marked `docker`, `slurm`, and `postgres` are excluded by the default
  `-m` in `pytest.ini`. Run them explicitly, for example
  `.venv/bin/python -m pytest test/integration -m slurm`.
- These tests use Testcontainers and start their own containers. Do not start
  containers by hand for them.
- If Docker is unavailable, report it as an environment failure. Do not skip
  the tests silently and do not report them as passed.
- Never commit runtime data under `docker/postgres/` (`database/`,
  `experiments/`, `logs/`, `metadata/`).

## Python and docstrings

- Add PEP484 type hints in the signature. Do not repeat types in the docstring
  or add `:type:`/`:rtype:` tags.
- Use Sphinx fields `:param name:`, `:return:`, and `:raise Type:`. Omit
  `:return:` when the function returns `None`.
- The first line of a docstring is a short title, then a blank line and the
  rest of the documentation.
- Docstrings are reStructuredText parsed by Sphinx. Use double backticks for
  literals such as ``experiment``. End an introductory line with `::` and
  indent code examples with spaces.
- Prefer `...` over `pass` for an intentionally empty body. Both are excluded
  from coverage by `.coveragerc`, but `...` reads as deliberate.
- A small, pure, self-contained function can use a doctest instead of a unit
  test. Do not write doctests that need docker, slurm, postgres, or network.
- Use `pathlib.Path` for filesystem paths and SQLAlchemy idioms for database
  code, not raw SQLite.

## TODO and FIXME comments

- A `TODO`, `FIXME`, or `XXX` comment is context, not a task. Do not implement,
  rewrite, or remove one unless the human asks for that specific item.
- If your change makes one obsolete or affects it, say so in your report and
  let the human decide.
- Do not add a new one without an issue reference, for example
  `# TODO: handle retries (#1234)`.

## Dead code

Ruff reports unused imports and locals. Vulture reports unused functions,
classes, methods, and attributes. It reads `[tool.vulture]` from
`pyproject.toml` (confidence 70, excluding `build/`, `.venv/`, and `docs/`).
Treat findings as candidates. Entry points, platform plugins, and wrappers are
referenced dynamically and can be false positives. Never delete a test or an
assertion to satisfy it. Vulture is not a required check.

## Before opening a pull request

Follow `.github/PULL_REQUEST_TEMPLATE.md`. A PR that ignores it can be closed.

1. Run `ruff check` on every changed Python file, including new untracked ones,
   then the required mypy job on its six packages. Fix what it reports.
2. Run the tests that cover the modules you touched, plus the doctests when you
   edited `autosubmit/`.
3. Update `CHANGELOG.md` and `docs/source/` only for user-facing changes or when
   behavior, configuration, or CLI help changes. Follow the existing CHANGELOG
   section and bullet style.
4. Update `pyproject.toml` when a dependency changes, keeping the correct extra
   group and `all` consistent.
5. Report the exact commands you ran and their result. Never call a partial run
   a full run.

## Hard rules

- Never commit, push, tag, or open a pull request unless the human asks. Apply
  changes in the working tree and let the human deliver them.
- Never rewrite history, rebase, or force-push. If the PR template asks to tidy
  the branch, stop and ask.
- Never run remote commands (`ssh`, `scp`, `sftp`, remote `rsync`), `gh`
  mutations, package publishing, `docker push`, or non-GET `curl`/`wget`.
- Never turn off a check. No blanket `# type: ignore`, no `# noqa`, no skipped
  test, no weakened assertion, no edits to `pytest.ini` or the ruff ignore
  list. Fix the code or ask.
- Never reformat, rename, or move code outside the changed lines. If a
  formatter touches unrelated lines, revert them. One concern per PR.
- Every bug fix needs a regression test that fails before and passes after.
  Before writing custom test logic, check the markers in `pytest.ini`, then
  `skipif`, `xfail`, `parametrize`, and `usefixtures`.
- Do not edit anything matched by `.gitignore`, such as `docs/build/`,
  `*.egg-info/`, `.coverage*`, `coverage.xml`, `htmlcov/`, and `dist/`.

## Security

- Never read or print `.env`, keys, credentials, or files under `.ssh`.
- Never put secrets in code, tests, logs, or commit messages.
- Integration tests use Testcontainers. Do not point them at a real remote host.

