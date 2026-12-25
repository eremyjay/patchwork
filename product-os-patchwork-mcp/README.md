# Product OS Patchwork MCP

[![Crates.io](https://img.shields.io/crates/v/product-os-patchwork-mcp)](https://crates.io/crates/product-os-patchwork-mcp)
[![Documentation](https://docs.rs/product-os-patchwork-mcp/badge.svg)](https://docs.rs/product-os-patchwork-mcp)
[![Rust 1.89+](https://img.shields.io/badge/rust-1.89%2B-orange.svg)](https://www.rust-lang.org)
[![License: GPL-3.0-only](https://img.shields.io/badge/License-GPL--3.0--only-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)

[Source on GitHub](https://github.com/eremyjay/patchwork/tree/main/product-os-patchwork-mcp)

An MCP server for a local Patchwork Workloom. It communicates with the native
CLI through the versioned Patchwork API over stdio.

## Feature flags

| Feature | Default | Description |
| --- | --- | --- |
| `observability` | no | Enable host-owned tool observation hooks. |

The default feature set is empty.

## Installation

Install both published packages with Cargo.

```sh
cargo install product-os-patchwork --locked
cargo install product-os-patchwork-mcp --locked
```

To install the versions in this checkout, run these commands from the repository root.

```sh
cargo install --path product-os-patchwork --locked
cargo install --path product-os-patchwork-mcp --locked
```

## Usage

Initialize a Workloom with `patchwork init` in the desired directory, then
start the server with its absolute path.

```sh
patchwork-mcp --workloom /absolute/path/to/workloom
```

## Configuration

The server uses the versioned Patchwork API over a subprocess. Set
`PATCHWORK_BIN` or pass `--patchwork-bin` to select the native executable.
Otherwise the server looks beside itself and then on PATH. The configured
Workloom is fixed for the lifetime of the server. Capability tokens can be
provided through `PATCHWORK_CAPABILITY_TOKEN`.

## Git and Patchwork coordination

The coordinator requires the VCS client package.
For a bootstrapped dual repository, enable the coordinator explicitly:

```sh
patchwork-mcp --workloom /path/to/repository --patchwork-bin /path/to/patchwork \
  --enable-coordinator --allow-coordinator-local-writes \
  --allow-coordinator-remote-writes --allow-coordinator-recovery
```
The configured path must be the repository root with local `.git` and `.patchwork`
directories. The coordinator rejects linked worktrees and redirected Git metadata.
Configure the repository for dual mode and bootstrap it with `vcs-client` before starting
the server.

Git hooks and configured Git filters may execute during writes. Use a repository and Git
configuration you trust.

The coordinator exposes these typed tools alongside the native Patchwork tools.

| Tools | Required server permissions |
| --- | --- |
| `vcs.status`, `vcs.reconcile_preview` | `--enable-coordinator` |
| `vcs.stage`, `vcs.commit` | Local writes |
| `vcs.push` | Remote writes |
| `vcs.fetch`, `vcs.pull` | Local and remote writes |
| `vcs.recover` | Local writes and recovery |
| `vcs.retry`, `vcs.reconcile_apply` | Local writes, remote writes and recovery |

Each write requires an `idempotency_key` of 1-128 ASCII letters, digits, dots, underscores
or hyphens. Reusing a key for the identical operation returns its stored result. Reusing
it for a different operation is rejected. Receipts live under
`.patchwork/adapters/git/mcp-operations` and survive server restarts.

They are retained until an operator removes them. Removing receipts also removes replay
protection for those keys.

Cancellation before starting leaves the repository unchanged. Once an operation starts, it
runs to completion and persists its result even if the client disconnects. An interrupted
process or failed receipt write can leave an unknown outcome. Inspect `vcs.status` and the
repository before recovery.

Pending keys are never replayed automatically. Recovery requires explicit permissions and,
when necessary, the exact observed Git HEAD or remote tips.

When native capability enforcement is enabled, the configured token must grant the
corresponding full-repository actions. Path-scoped grants are rejected for coordinated
operations because Git can affect arbitrary paths. Tokens are redacted from coordinator
inspection results and removed from Git and SSH child environments.

The coordinator flags govern the `vcs.*` tools. Existing `patchwork.*` tools retain their
native capability policy.

MCP protocol messages use stdout. Diagnostics use stderr. Patchwork and the
VCS client use Apache-2.0. This MCP package uses GPL-3.0-only. Dependencies
retain their own licenses.

## Tool observability

Enable `observability` and use `serve_stdio_with_log_trace` to supply a host-owned hook. Tool events report bounded operation categories, duration and outcome uncertainty. Tool arguments and credentials are excluded.

## Documentation

See the [API documentation](https://docs.rs/product-os-patchwork-mcp) and the
[native Patchwork guide](https://github.com/eremyjay/patchwork/tree/main/product-os-patchwork).

## License

Licensed under [GPL-3.0-only](LICENSE).
