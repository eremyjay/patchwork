# Public documentation policy

- Keep working notes, plans, and evaluation documents outside `public` and other public repositories. `AGENTS.md` may be included in public repositories.
- Public documentation should cover maintained usage, APIs, and releases. Keep temporary process documents in the private workspace.

# Version policy

- Default to patch version bumps only (the third component of `MAJOR.MINOR.PATCH`), such as `0.0.2` to `0.0.3`.
- Obtain explicit user approval before increasing a minor or major version, including `0.0.x` to `0.1.0`. Apply this rule to package versions and dependency upgrades.
- If a required change cannot be made with a patch version, explain the need and request approval before changing the minor or major version.

# Rust build profile policy

- Build Rust code with Cargo's optimized release profile by default. Include `--release` in `cargo build`, `cargo run`, `cargo test`, `cargo bench`, `cargo check`, and `cargo clippy` commands unless the user explicitly requests a debug or development build.
- For an explicitly requested debug build, use the repository's `--profile dev-debug` profile when full source-level debugging is needed. Otherwise use the specific profile the user requests.
- When invoking a script or task that builds Rust, inspect its selected profile and pass the release option when supported. Do not silently rely on Cargo's default `dev` profile.
- Formatting, metadata, and other commands that do not compile Rust code do not need a build profile.
