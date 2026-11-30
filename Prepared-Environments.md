# Prepared Environments

The developer agent runs in one sandbox image with no network. Without help it cannot run the tests of a repository that is not a plain Node project: there is no Python in the image and nothing can be installed. A **prepared environment** is an image of its own for one repository, with the runtime and the dependencies its tests need, so the developer can run the same checks CI runs. It is built from lock files without running any package script, behind an allowlist proxy, and it is **off until an owner turns it on**.

## What is supported

| Kind of repository | Needs | The developer's check command |
|---|---|---|
| **Python** | `requirements.txt` and a tests folder | `python -m pytest -q` (Debian's Python 3 and `pytest`) |
| **PHP** | `composer.json` and `composer.lock` | `/opt/env/bin/php-check`: `php -l` on every PHP file, then PHPStan with the repository's own `phpstan.neon` |
| **Node** | `package.json` and `package-lock.json`, at the root or up to two directories down | `/opt/env/bin/node-check`: the scripts the project defines, in the order `lint`, `typecheck`, `test`, `build` |
| **Go** | `go.mod` (and `go.sum` when it requires anything), at the root or up to two directories down | `/opt/env/bin/go-check`: `go build ./...`, `go vet ./...` and `go test ./...` for every module, offline |

They can be combined in one repository; a repository with several parts gets one environment and the command `/opt/env/bin/env-check`, which runs every check so one run shows everything that is wrong. **Rust is not supported yet**: the developer of a Rust project cannot run `cargo test` in the sandbox, and only the repository's CI does. Other kinds say why on the repository's card and keep working as before.

## Set it up once

Builds run in a container on an internal network, next to a second instance of the egress proxy that allows only the package hosts. Create them on the Docker host:

```bash
docker network create --internal -o com.docker.network.bridge.gateway_mode_ipv4=isolated tasklane-build
docker run -d --name tasklane-build-egress --network bridge --restart unless-stopped \
  --read-only --cap-drop ALL --security-opt no-new-privileges --memory 256m --pids-limit 128 \
  -e ALLOW=pypi.org,files.pythonhosted.org,deb.debian.org,security.debian.org,repo.packagist.org,packagist.org,api.github.com,codeload.github.com,github.com,registry.npmjs.org,go.dev,dl.google.com,proxy.golang.org \
  -v $PWD/docker/egress-proxy/proxy.py:/proxy.py:ro python:3.12-slim python3 /proxy.py
docker network connect tasklane-build tasklane-build-egress
```

The `gateway_mode_ipv4=isolated` option gives the Docker host no address on the network; without it the host is the network's gateway and every service it listens on at all addresses (the console, SSH) can be reached from the build. Run `python3 docker/egress-proxy/check_network.py` to check a network from the inside (for the build network add `--network tasklane-build --proxy tasklane-build-egress:3128 --allowed registry.npmjs.org`). It needs a recent Docker; on an older one the same effect takes a firewall rule on the host.

Then add to the daemon's environment and restart it:

```text
TASKLANE_ENV_NETWORK=tasklane-build
TASKLANE_ENV_PROXY=http://tasklane-build-egress:3128
```

The feature is on only when a network, a proxy and a base image are all known; the base image is the sandbox image (`TASKLANE_SANDBOX_IMAGE`, or the one set in the console), and it must be **Debian-based**, because the build uses `apt`. The proxy accepts only HTTPS to the hosts above, so apt is switched to `https` mirrors. Add hosts only for what you use: the five after `security.debian.org` are for PHP (Packagist, and GitHub where Composer fetches archives), `registry.npmjs.org` is for Node, and the last three are for Go. A build proxy made before Go was supported needs the three Go hosts added: create it again with the command above.

| Setting | Default | Meaning |
|---|---|---|
| `TASKLANE_ENV_BUILD_SECS` | 600 | Time limit of one build, 30 to 7200 seconds |
| `TASKLANE_ENV_MAX_GB` | 3 | Size limit of one image, 1 to 50 GB |
| `TASKLANE_ENV_PRIVATE_MODULES` | `on` | `off` stops a Go build from fetching a module of another repository of the same owner with a read-only token |

## Turn it on for a repository

Nothing is built until an owner opens **Repositories**, then **Settings and protected paths**, and presses **Prepare environment** under **Environment for the developer**. The card shows the state: **waiting to be built**, **building now**, **ready** (image, size, age), **failed** (the reason) or **not possible** (the reason, for example "no tests found" or "this is a Node project"). **Check again** compares the environment with the branch pull requests go to; **Turn off** makes the developer use the shared image again. Without the server setting the card says it needs `TASKLANE_ENV_NETWORK` and `TASKLANE_ENV_PROXY`.

## What happens

- The orchestrator reads the dependency files from the **branch pull requests go to, never from a ticket's branch**, and builds `tasklane-env/<owner>-<repo>:<hash>`. The hash covers the recipe, the base image and the files, so the same inputs reuse the same image and a build happens only when something changed.
- A loop looks for work every 20 seconds, compares a ready environment with the branch every 10 minutes, and tries a failed build again after 30 minutes, or at once with **Check again**.
- The **builder container** has no secret (the one exception is a Go module of another repository of the same owner, below), only the dependency files mounted read-only, all capabilities dropped except those `apt` needs, 2 GB of memory, 2 CPUs and 512 processes. It is removed afterwards, and so is its directory. A build over the time or size limit fails.
- A developer run in a repository with a ready environment starts in that image and may run the check command above, or the repository's own test command, which wins. The prompt says what is installed and that there is no network. The sandbox itself is unchanged: no network, read-only root, no capabilities. **Triage and review never use the image.**
- A change to a dependency file in a ticket does **not** change that ticket's environment. It takes effect after the change is merged and the environment is rebuilt. What a ticket writes can never change the environment its own tests run in.
- If the image is gone (the disk cleaner or a person removed it) the repository goes back to the queue and the run uses the shared image. If a build fails the repository keeps its last good environment or the shared image. Nothing is blocked.

## Python

A `requirements.txt` that names an address (`git+https://...`, `pkg @ https://...`), another file (`-r`, `-c`, `-e`) or another index (`--index-url`) cannot work behind the proxy and is refused with the line number.

## PHP

Debian's PHP 8.2 with the extensions the packages in `composer.lock` ask for (a fixed list; an extension that is not on it makes the repository "not possible" with its name), then `composer install --no-scripts --no-plugins` from the lock file, so **nothing a package carries runs during the build**; then PHPStan from Packagist, at the version the repository's CI pins (`PHPSTAN_VERSION` in `.github/workflows/ci.yml`) if it pins one. A repository with no `composer.lock`, or one that needs a PHP newer than 8.2, is refused. The `vendor` directory lives in the image and is **copied into the checkout** when a developer run starts, kept out of every commit through the mirror's `info/exclude`. Most PHP tests need a database, which the sandbox does not have, so those still cannot run. Composer fetches archives through GitHub's API, which allows 60 requests an hour to an anonymous address, so a project with a very large dependency set can fail to build until the hour has passed.

## Node

`npm ci --ignore-scripts` from the lock file, with the npm the sandbox image has. A lock file that takes a package from anywhere but `registry.npmjs.org` (a git or tarball address, a workspace, a `file:` link) is refused with the package's name; pnpm and yarn projects and npm workspaces are refused with that reason for now. A repository with several Node projects (a site in `web/`, an admin panel in `admin/`) gets all of them, up to four, each with its own check (`node-check-web`, `node-check-admin`). Directories that hold dependencies, build output or assets (`node_modules`, `vendor`, `dist`, `build`, `out`, `target`, `public`, `static`, `assets`, `docs`, `data`, `coverage`, anything that starts with a dot) are never searched for projects. `node_modules` lives in the image and is copied into the checkout when a run starts; it also lets a preview server start in the sandbox. A package that needs its install script (one that downloads a binary) does not work, because scripts are not run.

## Go

The build downloads the official Go release from `go.dev` (which sends it on to `dl.google.com`) and checks it against a SHA-256 pinned in the code before it unpacks it. It uses the oldest release it has that is at least what the `go` and `toolchain` lines of the `go.mod` files ask for (today 1.26.11 and 1.27.4); a `go.mod` that needs more is refused with the version it needs. Then `go mod download` fetches the modules from `proxy.golang.org`, one module at a time (up to six modules). Go checks every download against `go.sum`, so the checksum database is not asked. Go never fetches a toolchain by itself, and nothing a module carries runs during the build: no `go generate`, no `go install`, no cgo. The standard library is compiled once and kept in the image.

`go-check` keeps Go's temporary files and build cache in `/work/.tl-go` inside the checkout, with a `.gitignore` of its own so they never reach a commit (the sandbox's `/tmp` cannot run programs). A package that embeds a directory only a build makes (`//go:embed all:dist`) gets a placeholder for the length of the run. cgo is off, so a package that needs a C compiler and `go test -race` do not work. A test that needs an environment variable that CI sets needs it in the repository's **Test command**, which takes variables before the command; use only values that are not secrets, because the command is shown to the agent.

**Private modules.** A module of another repository of the same owner on GitHub (in a `require`, or as the target of a `replace`; at most eight repositories) is private. For each, the daemon asks the GitHub App for a token that can **read only that repository** (`contents: read`; the App must be installed on it, or the build fails with its name), writes the tokens into a file only the builder can read, and gives them to `git` for the downloads only, one header per repository address, so a token cannot reach another repository. Nothing about it is stored in the image: not the token, not the header, not Go's clone with its history. `go.sum` still decides: a module whose hash is not the committed one is refused and no image is made. A `replace` to a directory of the checkout and a `go.mod` with no `go.sum` are refused. It works only when the source says its repositories are on `github.com`.

## Disk and trust

Each environment is about 50 MB more than the sandbox image for a small project (a Go repository with Node projects measured 740 MB). They are tagged by repository, so the disk cleaner's rule (newest five tags of an image repository, never an image a container uses) applies to them.

Installing dependencies runs code from the package ecosystem during the build (an `sdist` can run a build script). The builder has no secret and can reach only the package hosts, which is the same trust a repository already gives its own CI. That is why it is off until a person turns it on for a repository.

## What has been verified

The repository documents these as run on real installations: a Python repository (build in 33 seconds, 301 tests offline in 7 seconds in the sandbox), a PHP application (build in 78 seconds, `php -l` over 288 files and PHPStan, all offline), a Python API with a React and Vite front end (build in 47 seconds, `env-check` in 22 seconds, a screenshot of the real login page), and a Go monorepo through the daemon's own build code (128 seconds, `env-check` in 69 seconds). Private Go modules were verified against a stand-in for `github.com`, not a real private repository. **Not verified:** Debian versions other than bookworm, repositories whose dependencies need system libraries, pnpm, yarn, npm workspaces, packages that need an install script, cgo, `go.work`, the arm64 Go toolchain, and Rust.

## See also

- [Agents and Sandbox](Agents-and-Sandbox) for the preview and the browser that need these environments
- [Repositories and Settings](Repositories-and-Settings) for the card
- [Operations](Operations) for the disk cleaner

Source of truth in the repository: [docs/design/09-repository-environments.md](https://github.com/kunci115/tasklane/blob/main/docs/design/09-repository-environments.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [crates/tasklane-orchestrator/src/envs.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-orchestrator/src/envs.rs), [docker/egress-proxy/](https://github.com/kunci115/tasklane/tree/main/docker/egress-proxy).
