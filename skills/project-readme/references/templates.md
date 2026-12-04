# README Archetypes and Stack Detection

Use this reference to extract verified facts from any codebase and pick the right README structure.

## Stack-Detection Matrix

Inspect these files first (or ask the user for equivalent facts) so commands and versions are never guessed:

| Stack / Ecosystem | Manifest / Lockfiles | Extract These Facts |
|---|---|---|
| JavaScript / TypeScript | `package.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock` | Package manager, Node/Bun engine version, `scripts` (`dev`, `build`, `test`, `lint`) |
| Python | `pyproject.toml`, `uv.lock`, `poetry.lock`, `requirements.txt` | Python version, installer (`uv`, `poetry`, `pip`), entry points, `pytest`/`ruff` commands |
| Go | `go.mod`, `Makefile`, `.goreleaser.yml` | Go version, module path, `cmd/` binaries, `go test ./...` flags |
| Rust | `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml` | MSRV, crate/binary name, feature flags, `cargo test` / `cargo run` |
| JVM (Java / Kotlin) | `pom.xml`, `build.gradle(.kts)`, `gradlew` | JDK version, wrapper command (`./gradlew` vs `./mvnw`), main class |
| C / C++ / Zig | `CMakeLists.txt`, `Makefile`, `meson.build`, `build.zig` | Compiler/toolchain requirements, build dir steps, target binaries |
| .NET / C# | `*.sln`, `*.csproj`, `global.json` | .NET SDK version, `dotnet restore/build/test/run` targets |
| Containers / Infra | `Dockerfile`, `compose.yaml`, `main.tf`, `Chart.yaml` | Exposed ports, required env vars, volumes, Terraform/Helm inputs |
| Task Runners / CI | `Makefile`, `justfile`, `.github/workflows/*.yml` | Canonical lint, test, build, and release commands used in CI |

## Archetype Templates

Omit any section that does not apply. Keep headings plain (no emojis).

### 1. Library / SDK / Package

~~~markdown
# <package-name>

<One-sentence factual summary: what it does and where it runs.>

## Install

```<shell>
<single install command>
```

## Quickstart

```<lang>
<10-20 line minimal, complete working example with imports and expected output comment>
```

## API Overview

| Function / Class | Purpose |
|---|---|
| `foo(opts)` | Concise behavior |

<Link to full API docs if larger than ~10 symbols.>

## Configuration / Options

| Option | Type | Default | Description |
|---|---|---|---|
| `timeoutMs` | `number` | `5000` | Request timeout in milliseconds |

## Development

```<shell>
<clone, install deps, run tests>
```

## License

<License name> (see `LICENSE`).
~~~

### 2. CLI Tool

~~~markdown
# <cli-name>

<One-sentence factual summary of what the CLI transforms, inspects, or automates.>

## Install

```<shell>
<primary install method: homebrew, cargo, go install, pipx, binary release>
```

## Usage

```<shell>
<cli-name> <subcommand> [flags] <args>
```

### Common Examples

```<shell>
# Describe concrete task 1
<command>

# Expected output (when helpful)
<concise output>
```

## Flags and Environment Variables

| Flag | Env Var | Default | Description |
|---|---|---|---|
| `--config`, `-c` | `APP_CONFIG` | `./config.toml` | Path to config file |

## Exit Codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Runtime error |
| `2` | Invalid arguments or config |

## Building from Source

```<shell>
<build and test commands>
```

## License

<License name>.
~~~

### 3. Web App / Backend Service

~~~markdown
# <project-name>

<One-sentence summary of what the service does, who uses it, and core stack.>

## Architecture

<Optional 3-6 node Mermaid diagram or 3-bullet data flow summary.>

## Prerequisites

- <Runtime + exact min version>
- <Database / external service + version, or Docker>

## Local Setup

```bash
git clone <repo-url>
cd <repo-dir>
cp .env.example .env
<install deps>
<run migrations / seed if needed>
<start dev server>
```

Verify it is running:

```bash
<healthcheck curl or expected URL/port>
```

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `DATABASE_URL` | Yes | - | PostgreSQL connection string |
| `PORT` | No | `8080` | HTTP listen port |

## Common Commands

| Task | Command |
|---|---|
| Run tests | `<cmd>` |
| Lint / format | `<cmd>` |
| Production build | `<cmd>` |

## Documentation

- [Architecture](docs/architecture.md)
- [API Reference](docs/reference/api.md)
- [Deployment](docs/guides/deployment.md)

## License

<License name>.
~~~

### 4. Monorepo

~~~markdown
# <workspace-name>

<One-sentence description of the product or platform contained in this monorepo.>

## Workspace Layout

| Path | Package / App | Stack | Purpose |
|---|---|---|---|
| `apps/web` | Web frontend | TypeScript / React | User dashboard |
| `apps/api` | Core API | Go | REST and webhook server |
| `packages/shared` | Shared types | TypeScript | Schema definitions |

## Prerequisites

- <Workspace tool + version>

## Quickstart

```bash
<install workspace deps>
<start all or targeted app>
```

## Common Workspace Commands

| Scope | Command |
|---|---|
| All tests | `<cmd>` |
| Single package | `<cmd>` |
| Typecheck & lint | `<cmd>` |

## Package Docs

Link directly to each package's README and root `docs/` guides.

## License

<License name>.
~~~