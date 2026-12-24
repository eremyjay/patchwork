# Patchwork

Patchwork provides native version control for agent workflows and an MCP server for Worklooms.

| Package | Purpose |
| --- | --- |
| [product-os-patchwork](product-os-patchwork/README.md) | Native CLI and library |
| [product-os-patchwork-mcp](product-os-patchwork-mcp/README.md) | MCP server |

Build and test from the repository root.

```sh
cargo build --release --locked --workspace
cargo test --release --locked --workspace -- --test-threads=1
```

The native package is Apache-2.0. The MCP package is GPL-3.0-only. Each package includes its license.

The MCP server uses the published [VCS client](https://github.com/eremyjay/product-os/tree/main/product-os-vcs-client).
The workspace patches the native crate so both packages use the same implementation during development.
