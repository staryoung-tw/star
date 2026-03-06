# AGENTS.md

## Cursor Cloud specific instructions

This repository (`star`) is currently an **empty project skeleton** with no language or framework chosen yet. There is no executable code, no dependencies, no build system, and no services to run.

### Current state

- The `main` branch contains only `README.md`.
- Branch `origin/cursor/project-initial-setup-6726` adds `.editorconfig` and `.gitignore` (multi-language patterns for Node, Python, Java/JVM, Go).
- No `package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, `Cargo.toml`, or any other dependency file exists.
- No Dockerfile, docker-compose, Makefile, or CI configuration exists.

### Lint / Test / Build / Run

There are currently **no commands** to lint, test, build, or run. Once a language/framework is chosen and code is added, update this section accordingly.

### Notes for future agents

- When code is added, install the appropriate toolchain and update the VM environment update script via `SetupVmEnvironment`.
- The `.editorconfig` on the setup branch specifies 2-space indentation and UTF-8; follow these conventions if contributing code.
