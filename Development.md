# Development

This page is for people who change tasklane: how to build it, how to run it from source, how to run every test suite that CI runs, the rules a change must keep, how the model evaluations work, and how a maintainer cuts a release. It describes the repository as of release 0.1.0-alpha.5. The rules come from `CONTRIBUTING.md`, the workflows in `.github/workflows` and the code.

## What you need

| Tool | For |
|---|---|
| A stable Rust toolchain with `rustfmt` and `clippy` | The workspace (edition 2021). The release image builds with `rust:1-bookworm` |
| Postgres (14 or newer; CI uses 16) with a superuser account | The integration tests, which create and drop their own databases |
| Python 3 (CI uses 3.12) | The plug-ins and their tests, the egress proxy, the watchdog, the GBrain gateway and the evals. All use only the standard library |
| Node | `node --test` for the console's scripts, and the Claude Code CLI inside the image (the image uses Node 22) |
| Docker | The image build, the sandbox, and a development database |

## Layout

| Path | What |
|---|---|
| `crates/tasklane-core` | Pure domain rules: ticket states, who may move them, risk levels, protected paths |
| `crates/tasklane-queue` | The Postgres job queue |
| `crates/tasklane-orchestrator` | The worker: triage, develop, pull request, CI, review and merge by calling plug-ins |
| `crates/tasklane-plugin` | The plug-in wire protocol |
| `crates/tasklane-server` | The daemon: HTTP API, web console, chat bridge. The console's CSS and scripts are in `assets/` |
| `plugins/` | `source-github`, `source-gitlab`, `engine-claude`, `engine-cli`, `chat-telegram` and `_template` |
| `contrib/` | `watchdog`, `gbrain-context-gateway`, `evals-live` |
| `docker/` | The sandbox's preview tools and the egress proxy, with their tests |
| `evals/` | Fixed model cases for the roles, and their baseline |
| `migrations/` | The Postgres schema, `NNNN_name.sql`, 45 files at alpha.6 |

## Build and test

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
TASKLANE_TEST_DATABASE_URL=postgres://tasklane:tasklane@127.0.0.1:5432/postgres \
  cargo test --workspace
```

The database tests need a Postgres superuser URL in `TASKLANE_TEST_DATABASE_URL`. Without it they are skipped, and `TASKLANE_REQUIRE_DB=1` (which CI sets) turns a missing database into a failure. The other suites CI runs:

```bash
node --test crates/tasklane-server/assets/*.test.js           # the console scripts that have a part with no page in it
for d in plugins/*/ docker/preview/ docker/egress-proxy/ contrib/watchdog/ contrib/gbrain-context-gateway/ evals/; do
  python3 -m unittest discover -s "$d" || break
done
python3 evals/run_evals.py --validate                          # checks the eval case files, no model
docker build -t tasklane:ci . && docker run --rm tasklane:ci --help
```

CI (`.github/workflows/ci.yml`) runs on every push to `main` and every pull request, in four jobs: **rust** (format check, clippy with warnings as errors, the workspace tests against Postgres 16, and the Node tests), **python-plugins** (the loop above and the eval validation), **schema** (applies `migrations/0001_init.sql` to a clean Postgres) and **image** (builds the image and runs `--help`). A change should pass all four.

## Run it from source

```bash
docker compose up -d db                                  # a development Postgres (user, password and database: tasklane)
export TASKLANE_DATABASE_URL=postgres://tasklane:tasklane@127.0.0.1:5432/tasklane
export TASKLANE_PLUGIN_DIR=$PWD/plugins                  # the default, /opt/tasklane/plugins, exists only in the image
export TASKLANE_DATA_DIR=$PWD/data
TASKLANE_BIND=127.0.0.1:8080 cargo run -p tasklane-server
```

The daemon needs `git`, `python3` and `openssl` on `PATH`, and the Claude Code CLI for real agent runs. `tasklane doctor` (`cargo run -p tasklane-server -- doctor`) checks the setup. On the first start the admin token is printed once.

> **Warning:** the development `docker-compose.yml` mounts `migrations/` into the Postgres image's init folder, so it loads the schema when the database is first created, and the daemon applies the same migrations again when it starts. The migrations use no `IF NOT EXISTS`. Whether the daemon starts cleanly on a database prepared that way was not verified for this page. If it stops with an "already exists" error, point the daemon at a Postgres that was not initialised from `migrations/` (for example `docker run -d -e POSTGRES_PASSWORD=tasklane -p 127.0.0.1:5433:5432 postgres:16`, with the URL changed to match), so that the daemon creates the schema itself.

## Rules a change must keep

From `CONTRIBUTING.md`:

- Keep the rules in the threat model (`docs/design/04-threat-model.md`, section 4) true in every change. A change that weakens one needs a design discussion first. They are summarized in [Safety Model](Safety-Model).
- Plug-ins are separate programs that speak the JSON-lines protocol; the Python ones use only the standard library ([Writing a Plugin](Writing-a-Plugin)).
- Tests that depend on a real service must say so and must be skipped by default.

From the code and the operations guide:

- **Migrations are expand-only.** Add columns and tables; never drop or rename in the same release, so the old binary keeps working until it has exited. The orchestrator crate rebuilds when a migration file is added.
- **State the cost.** Functions say what they scale with in a doc comment (`Cost: O(...)`), and the newer design notes have a cost table. A loop that grows with the log, the repositories or the tickets should say so and be indexed.
- **Secrets stay out of messages.** Tokens and keys are never logged or put in an error message, and the plug-ins' tests check for it.
- **Untrusted text is data.** Ticket text, comments, diffs and chat messages never change a level or approve anything.

## Changelog

`CHANGELOG.md` has an `Unreleased` section at the top. Each entry starts with a bold summary of the change and then says what was wrong and what changed, and each real run's findings are recorded there. Add an entry in the same change.

## Evaluations

`evals/` measures whether a prompt, a model or an engine does its job, which the tests of the code around the model cannot tell. `evals/cases/*.jsonl` holds 41 cases for six roles (triage, reviewer, duplicate, planner, steward, device). A baseline from a real run was written on 2026-11-25 with `claude-sonnet-5-5`: 120 of 123 runs passed (three runs of each case). CI validates the case files and the runner with a stand-in engine; it never calls a model.

```bash
python3 evals/run_evals.py --validate                     # no model
TASKLANE_SANDBOX=docker ANTHROPIC_API_KEY=... python3 evals/run_evals.py --repeat 3
python3 evals/run_evals.py --role reviewer                # one role
python3 evals/run_evals.py --engine "python3 plugins/engine-cli/engine_cli.py"
```

A run exits with 1 when a case passes less often than the baseline (minus `--tolerance`) or an engine call failed; `--write-baseline` saves new numbers. Run the evals before you ship a change to a prompt or a model. `contrib/evals-live/run.sh` runs them with the daemon's own sandbox settings and credential; start it yourself, from your own shell.

## Releases (maintainers)

The steps, as `CONTRIBUTING.md` lists them:

1. Raise the version in `Cargo.toml` (`cargo check` refreshes `Cargo.lock`).
2. Give the CHANGELOG its release heading (for example `## 0.1.0-alpha.6 (2026-11-30)`).
3. Update the status line in the README.
4. Write `.github/release-notes/<tag>.md`. It is shown above the generated list on the release page. The alpha.5 and alpha.6 notes are built from the same four headings: what to do **before you upgrade**, **what changed**, **install**, and **what was tested** (and what was not).
5. Push an annotated tag `v<version>`.

Pushing a tag that starts with `v` runs `.github/workflows/release.yml`. It builds the image and pushes `ghcr.io/kunci115/tasklane:<tag>`, reads `.github/release-notes/<tag>.md` as the body (when the file exists) with the generated notes below it, and publishes a GitHub release. **A tag with a hyphen** (`v0.1.0-alpha.6`) is a pre-release: the release is marked as one and the image does not get the `latest` tag. A tag without a hyphen gets `latest` as well.

## Contributing

New ticket sources and agent engines, and reports of real runs, are the most useful contributions. Open an issue first to say which one you take, keep a plug-in standard-library only if you can, and include tests ([Support and Community](Support-and-Community)).

## See also

- [Architecture](Architecture) for how the crates fit together
- [Writing a Plugin](Writing-a-Plugin) for the protocol
- [Releases](Releases) for what each release changed

Source of truth in the repository: [CONTRIBUTING.md](https://github.com/kunci115/tasklane/blob/main/CONTRIBUTING.md), [.github/workflows/ci.yml](https://github.com/kunci115/tasklane/blob/main/.github/workflows/ci.yml), [.github/workflows/release.yml](https://github.com/kunci115/tasklane/blob/main/.github/workflows/release.yml), [docs/evals.md](https://github.com/kunci115/tasklane/blob/main/docs/evals.md), [Dockerfile](https://github.com/kunci115/tasklane/blob/main/Dockerfile).
