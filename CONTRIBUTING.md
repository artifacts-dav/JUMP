# Contributing to JUMP

Development focuses on the MCP server (`jump mcp`). The optional commands for testing with external AI models (`jump agent`, `jump models`) run independently of the server.

[Issues](#issues) · [Build from source](#build-from-source) · [Tests](#tests) · [Validation status](#validation-status) · [Pull requests](#pull-requests)

## Issues

Search existing issues first, then use the matching form:

- **Bug report:** something fails or behaves differently from the documentation.
- **Feature or improvement:** new behavior, or changes to existing behavior or documentation.

Open an issue before starting a large change or one that affects permissions, the `jump.*` API, or the MCP/HTTP contract. Small fixes can go straight to a pull request.

### Security reports

Do not publish vulnerability details in an issue. Use **Report a vulnerability** in the repository's [Security tab](https://github.com/BunBnnuy/JUMP/security). If that option is not available, open an issue that only asks for a private contact channel.

### Sensitive data

Remove tokens, API keys, window titles, typed text, and personal data from logs and screenshots. HTTP server logs can contain sensitive operational data; review them before sharing an excerpt.

## Build from source

You need an interactive Windows 10/11 x64 session, stable Rust with the MSVC toolchain, and Visual Studio Build Tools with C++ support.

```powershell
git clone https://github.com/BunBnnuy/JUMP.git
cd JUMP
cargo build --release --locked -p jump-mcp
(Resolve-Path .\target\release\jump.exe).Path
```

Use the printed path in your [MCP client configuration](README.md#configure-your-mcp-client).

### Project layout

| Path | Contents |
| --- | --- |
| `crates/jump-core` | Windows integration: input, capture, UI Automation, windows, clipboard, overlay, desktop control |
| `crates/jump-codemode` | QuickJS runtime, `jump.*` API, permission policy, and API reference (`src/help.md`) |
| `crates/jump-mcp` | `jump` executable, MCP server, and stdio/HTTP transports |
| `crates/jump-agent` | Optional harness for external AI models |
| `scripts/http`, `scripts/release` | HTTP launcher and release packaging |
| `tests/http` | HTTP end-to-end and launcher lifecycle tests |

## Tests

Run these for every code change:

```powershell
cargo check --workspace --locked
cargo test --workspace --locked
```

Add the checks for the area you changed:

| Area | Command |
| --- | --- |
| MCP server or policy | `powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\test-mcp.ps1 -Exe .\target\release\jump.exe` |
| HTTP transport | `node .\tests\http\e2e.mjs` |
| `scripts/http` | `powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\http\installer-mock.ps1` |
| `scripts/release` | `powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\release\test-release.ps1` |

- `test-mcp.ps1` needs the release build above. The two `tests/http` commands use `target\debug\jump.exe`; build it with `cargo build --locked -p jump-mcp`.
- `e2e.mjs` requires Node.js and captures the screen. Set `$env:JUMP_E2E_NO_DESKTOP = '1'` first to skip the capture.
- Test changes to input, capture, windows, or the overlay manually in a test session or VM. JUMP controls the real desktop.

### Validation status

The workspace has 126 noninteractive unit tests, including 37 for the MCP server and HTTP transport. They cover policy, cache validation, privacy helpers, the CodeMode bridge, MCP request handling, HTTP transport and sessions, and overlay/control helpers. HTTP launcher results are in [docs/HTTP.md](docs/HTTP.md#validation-and-known-limits).

These areas still need live verification on interactive Windows:

- Multiple JUMP instances.
- Multiple monitors and DPI scales.
- Interruption, clipboard, capture, and native controls.
- Performance, and other edge cases of similar risk.

## Pull requests

1. Create a branch from `main` named after the change, following [Conventional Branch](https://conventionalbranch.org/): `feature/window-filter`, `bugfix/clipboard-restore`.
2. Write commits as [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `fix(core): restore clipboard after paste`. Useful scopes are `core`, `codemode`, `mcp`, `agent`, `http`, and `release`.
3. Keep each pull request to one purpose. The codebase is not fully `rustfmt`-clean, so do not include formatting changes to unrelated code.
4. Add or update tests for changed behavior.
5. Update the documentation the change affects: `crates/jump-codemode/src/help.md` for the `jump.*` API, `docs/HTTP.md` for the HTTP contract, and `docs/GUIDE.md` or `README.md` for configuration and usage.
6. Fill in the pull request template, including any check you could not run.

Changes to permissions must keep `observe` as the default and invalid configuration failing closed. Never commit `.env` files, tokens, logs, or screenshots containing personal data.

The project declares the MIT license in `Cargo.toml`; contributions are accepted under the same license.
