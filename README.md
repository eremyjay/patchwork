# Patchwork

[![CI](https://github.com/eremyjay/patchwork/actions/workflows/ci.yml/badge.svg)](https://github.com/eremyjay/patchwork/actions/workflows/ci.yml)
[![Rust 1.89+](https://img.shields.io/badge/rust-1.89%2B-orange.svg)](https://www.rust-lang.org)

Patchwork is native local version control for parallel, agent-driven work. It
provides a CLI and Rust library for Worklooms, plus an MCP server for agents.
A Workloom is a working directory associated with a named thread of revisions.

## Packages

| Package | Purpose | License |
| --- | --- | --- |
| [product-os-patchwork](product-os-patchwork/README.md) | Native CLI and library | Apache-2.0 |
| [product-os-patchwork-mcp](product-os-patchwork-mcp/README.md) | MCP server over stdio | GPL-3.0-only |

The MCP server uses the [Product OS VCS client](https://github.com/eremyjay/product-os/tree/main/product-os-vcs-client)
for optional Git and Patchwork coordination.

## Quick start

From the repository root, install the CLI and MCP server from this checkout.

```sh
cargo install --path product-os-patchwork --locked
cargo install --path product-os-patchwork-mcp --locked
mkdir example-workloom
cd example-workloom
patchwork init
printf 'Hello, Patchwork!\n' > hello.txt
pw include hello.txt
pw record -m "Add greeting"
pw status
```

To connect an MCP client to the initialized Workloom, run
`patchwork-mcp --workloom /absolute/path/to/example-workloom`.

## Build and test

Run these commands from the repository root.

```sh
cargo build --release --locked --workspace
cargo test --release --locked --workspace -- --test-threads=1
```

## Documentation

- [Native CLI and library guide](product-os-patchwork/README.md)
- [MCP server guide](product-os-patchwork-mcp/README.md)
- [Support and compatibility](product-os-patchwork/SUPPORT.md)
- [Recovery and operations](product-os-patchwork/OPERATIONS.md)

Each package includes its own license.
