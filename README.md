# aintos CLI releases

Release downloads for `aintos`, the CLI an **aintos runner** machine installs.
The same one binary is the runner (`aintos runner`), the task board's MCP
server it starts for each agent (`aintos mcp`) and the mode B developer hook.

This repository holds no source. The code is in the private
[`hix-internal-ai/aintos`](https://github.com/hix-internal-ai/aintos)
repository, and its CI (the `CLI release` job in `.github/workflows/ci.yml`)
publishes every build here as well, so that a runner machine, or a person
without access to the source, can download it with a browser, `curl` or
PowerShell. The board's **Runners** page links here when the web app's
`AINTOS_CLI_RELEASES_URL` is set to this repository's URL.

## Releases

| Release | Published when | `aintos version` prints |
|---|---|---|
| `v0.4.0`, … | A `v*` tag is pushed in `aintos`. A tag with a pre-release part (`v0.4.0-rc.1`) makes a pre-release | `0.4.0` |
| `cli-dev` (pre-release) | A push to `dev` in `aintos` that changes the CLI. Deleted and made again each time | `dev-<commit>`, e.g. `dev-44740f8` |
| `cli-staging` (pre-release) | Same, for `staging` | `staging-<commit>` |

**Take the release the control plane runs**: `GET /version` on its API, or
the board's Runners page, which names it. A runner older than its control
plane keeps running sessions but does not know what was added since, so
download again when the control plane is upgraded (for `cli-dev` and
`cli-staging`, whenever that stack is redeployed).

Each release has one file per platform, and `SHA256SUMS`:

| Machine | File |
|---|---|
| macOS, Apple silicon | `aintos-darwin-arm64` |
| macOS, Intel | `aintos-darwin-amd64` |
| Linux, x86-64 | `aintos-linux-amd64` |
| Linux, arm64 | `aintos-linux-arm64` |
| Windows, x86-64 | `aintos-windows-amd64.exe` |

The macOS binaries are signed with the company's Developer ID certificate and
notarized by Apple, so a copy downloaded with a browser starts too
(`codesign -dv aintos-darwin-arm64` names the certificate). A release CI
published without the signing secrets is unsigned: a browser's copy of it
will not start until `xattr -d com.apple.quarantine aintos-darwin-arm64`.
`curl` and `gh` do not set that attribute.

## Install

Set `TAG` to the release the control plane runs (`v0.4.0`, `cli-dev`, …).
The URL is `https://github.com/hix-internal-ai/aintos-cli/releases/download/<tag>/<file>`.

### macOS

```bash
TAG=v0.4.0
FILE=aintos-darwin-arm64            # Intel: aintos-darwin-amd64
BASE=https://github.com/hix-internal-ai/aintos-cli/releases/download/$TAG
curl -fLO "$BASE/$FILE" -fLO "$BASE/SHA256SUMS"
shasum -a 256 -c SHA256SUMS --ignore-missing
sudo mkdir -p /usr/local/bin
sudo install -m 0755 "$FILE" /usr/local/bin/aintos
aintos version
```

### Linux

```bash
TAG=v0.4.0
FILE=aintos-linux-amd64             # arm64: aintos-linux-arm64
BASE=https://github.com/hix-internal-ai/aintos-cli/releases/download/$TAG
curl -fLO "$BASE/$FILE" -fLO "$BASE/SHA256SUMS"
sha256sum -c SHA256SUMS --ignore-missing
sudo install -m 0755 "$FILE" /usr/local/bin/aintos
aintos version
```

### Windows

In PowerShell, as the user the runner will run as:

```powershell
$Tag  = "v0.4.0"
$Base = "https://github.com/hix-internal-ai/aintos-cli/releases/download/$Tag"
New-Item -ItemType Directory -Force C:\aintos | Out-Null
Invoke-WebRequest "$Base/aintos-windows-amd64.exe" -OutFile C:\aintos\aintos.exe
Invoke-WebRequest "$Base/SHA256SUMS" -OutFile C:\aintos\SHA256SUMS
$want = (Select-String -Path C:\aintos\SHA256SUMS -Pattern 'aintos-windows-amd64.exe').Line.Split(' ')[0]
$got  = (Get-FileHash C:\aintos\aintos.exe -Algorithm SHA256).Hash.ToLower()
if ($got -ne $want) { throw "checksum mismatch: $got" }
C:\aintos\aintos.exe version
```

Git for Windows is required: a project's checks are written for `sh`, and the
runner runs them with Git's `sh.exe`.

### With `gh`

```bash
gh release download v0.4.0 --repo hix-internal-ai/aintos-cli --pattern 'aintos-*' --pattern SHA256SUMS
gh release download cli-dev --repo hix-internal-ai/aintos-cli --pattern 'aintos-*' --pattern SHA256SUMS --clobber
```

Keep the binary at a fixed path: the runner starts that same file as each
agent's MCP server.

## Start a runner

The runner's name and secret are registered on the control plane first
(`AINTOS_RUNNER_TOKENS`, or the board's Runners page for a runner an
organization registers). The secret goes in the environment, not in
`--secret`: a flag is visible to anyone who lists processes.

```bash
export AINTOS_RUNNER_SECRET=…
aintos runner --api https://aintos.example.com --name mac-mini-1
```

The log says `runner started` with its name, executors and labels, and the
board's Runners page shows it online.

| Flag | Environment variable | Default | Meaning |
|---|---|---|---|
| `--api` | `AINTOS_API_URL` | `http://127.0.0.1:8787` | The control plane's public URL |
| `--name` | `AINTOS_RUNNER_NAME` | `local` | This runner's name |
| `--secret` | `AINTOS_RUNNER_SECRET` | none (required) | This runner's secret |
| none | `AINTOS_RUNNER_HOME` | `~/.aintos-runner` | Its credential, and in `data/` its worktrees, repository caches and session files. Absolute (or `~/…`) |
| `--executors` | `AINTOS_RUNNER_EXECUTORS` | the CLIs found on `PATH` | `claude`, `codex`, `gemini`, `grok`, `antigravity`, `mock` |
| `--labels` | `AINTOS_RUNNER_LABELS` | none | Added to those it finds (OS, `android`, `java`, `flutter`, `node`, `xcode`) |
| `--repos` | `AINTOS_RUNNER_REPOS` | none (any path) | Folders the local repositories it works on must be in |
| `--parallel` | none | `2` | Sessions run at once |

The machine also needs git and the agent CLIs it offers, each signed in as the
runner's user. Keeping it running (launchd, systemd, Task Scheduler), plan
seats, mobile and E2E toolchains, token rotation and troubleshooting are in
the runner machine runbook, `docs/runbooks/runner-machine.md` in `aintos`.

## Maintaining this repository

Nothing here is edited by hand except this README. CI in `aintos` writes the
releases with two settings of that repository:

- `CLI_RELEASES_REPO`, an Actions **variable**: `hix-internal-ai/aintos-cli`.
  Unset, nothing is published here.
- `CLI_RELEASES_TOKEN`, an Actions **secret**: a fine-grained token with
  **Contents: read and write** on this repository alone. The workflow's own
  token writes only to `aintos`.

A release's tag here points at this repository's default branch, so the
branch must have at least one commit; the release notes name the `aintos`
commit the files were built from. A `v*` release is created once and its
files replaced on a re-run; `cli-dev` and `cli-staging` are deleted, tag and
all, and made again by every publish, so do not attach anything to them by
hand.
