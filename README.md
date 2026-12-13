# Alfred CLI

[![CI](https://github.com/Vinicius0812/alfred-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/Vinicius0812/alfred-cli/actions/workflows/ci.yml)

Alfred is an open source CLI for secure, explicit, and auditable development
automation. It turns project checks into versioned workflows while keeping
execution inspectable: structured commands run without a shell, sensitive
operations require policy-based confirmation, and every run can produce a
local audit record.

```text
       /\                 /\
      /  \__         __/  \
      \     \_______/     /
       \____/ ALFRED \____/
```

The interface is available in English and Brazilian Portuguese.

## Highlights

- strict, typed `alfred.yaml` configuration with actionable validation;
- duplicate-key, alias, size, depth, path, symlink, and environment guardrails;
- local preset inheritance, restricted to the project by default;
- structured `command` + `args` execution without a platform shell;
- explicit opt-in and confirmation for exceptional shell steps;
- risk classes for read, local write, network, Git write, and destructive work;
- dry-run planning, timeouts, Ctrl+C cancellation, and stable exit codes;
- secret redaction from subprocess output and audit diagnostics;
- local JSON audit records under `.alfred/runs`;
- human-readable or JSON output for automation;
- a secure Go preset and completions for Bash, Zsh, and PowerShell;
- a release pipeline configured to produce checksums, SBOMs, provenance
  attestations, and post-publication smoke tests.

## Install

### Published binary

The latest published version is [v0.1.0](https://github.com/Vinicius0812/alfred-cli/releases/tag/v0.1.0).
Download the archive for your OS and architecture and `checksums.txt` from
that release. [Verify the checksum](#verify-a-release) before extracting the
archive. It contains `alfred.exe` on Windows or `alfred` on Linux and macOS.

The v0.1.0 binary **does not include the workflow engine**. To try
`alfred workflow list` or `alfred run verify --dry-run`, build from source.
The planned v0.2.0 release is not published yet.

### Build from source

With Git and Go 1.26 or later installed, clone the repository and build the
current development version.

Windows PowerShell:

```powershell
git clone https://github.com/Vinicius0812/alfred-cli.git
cd alfred-cli
New-Item -ItemType Directory -Force -Path bin | Out-Null
go build -trimpath -o bin/alfred.exe ./cmd/alfred
.\bin\alfred.exe --version
```

Linux or macOS:

```bash
git clone https://github.com/Vinicius0812/alfred-cli.git
cd alfred-cli
mkdir -p bin
go build -trimpath -o bin/alfred ./cmd/alfred
./bin/alfred --version
```

For the examples below, add the binary's directory to your `PATH` or replace
`alfred` with the full path to the binary.

## Quick start

In a project directory, use the source build to create a minimal configuration:

```bash
alfred init --project example-api
```

For a Go project, create the secure preset:

```bash
alfred init --project example-api --preset go-secure
alfred config validate
alfred workflow list
alfred run verify --dry-run
alfred run verify
```

The `go-secure` preset runs tests, static analysis, module verification, and
`govulncheck`. Its networked vulnerability scan is identified in the plan and
requires confirmation by default.

## Commands

```text
alfred menu
alfred init [--project name] [--preset basic|go-secure] [--force]
alfred doctor
alfred config validate [--output text|json]
alfred config explain [--output text|json]
alfred workflow list [--output text|json]
alfred run <workflow> [--dry-run] [--yes] [--timeout duration] [--output text|json]
alfred run list [--output text|json]
alfred run show <id> [--output text|json]
alfred completion <bash|zsh|powershell>
alfred version
alfred help
```

See [Command Reference](docs/commands.md) for behavior, examples, output
contracts, and exit codes.

## Configuration example

```yaml
version: 1

project:
  name: example-api

policies:
  confirm_network_actions: true
  confirm_git_actions: true
  confirm_destructive_actions: true
  audit: true

workflows:
  verify:
    description: Validate the Go project
    steps:
      - name: Run tests
        command: go
        args: [test, ./...]
        risk: read
        timeout: 10m
```

Structured arguments are passed directly to the executable. Alfred does not
concatenate them into a shell command. Review [Configuration v1](docs/configuration-v1.md)
and [Secure Workflows](docs/workflows.md) before enabling shell steps.

## Language

```bash
alfred --lang en help
alfred --lang pt-BR menu
```

Set `ALFRED_LANG=en` or `ALFRED_LANG=pt-BR` to select a default. Unsupported
language values are rejected instead of silently falling back.

## Verify a release

Compare your archive's SHA-256 hash with the line for that exact filename in
`checksums.txt` from the same release before extracting the archive. For example,
on Windows PowerShell for the published x64 archive:

```powershell
Get-FileHash -Algorithm SHA256 .\alfred_v0.1.0_windows_amd64.zip
```

On Linux use `sha256sum <archive>`; on macOS use `shasum -a 256 <archive>`.
If the hashes do not match, do not use the download. The v0.1.0 release
provides checksums; the [release guide](docs/release.md) describes provenance
attestations and SBOMs for future releases.

## Security model

Treat `alfred.yaml` as code. Alfred applies guardrails and makes behavior
auditable, but it is not an operating-system sandbox. A confirmed command runs
with the current user's permissions. Remote presets are not supported and
external local presets require the explicit `--allow-external-extends` trust
decision.

See [Security Policy](SECURITY.md), [Secure Workflows](docs/workflows.md),
[Architecture](docs/architecture.md), [Interface Identity](docs/identity.md),
and [Release Roadmap](docs/roadmap.md).

## Roadmap

The workflow engine and secure execution baseline form the `v0.2.0` scope.
Provider-agnostic, review-before-use commit message assistance and Docker
Compose adapters remain future features; neither will bypass the same planning,
confirmation, audit, and secret-handling rules.

## License

Alfred is released under the [MIT License](LICENSE).
