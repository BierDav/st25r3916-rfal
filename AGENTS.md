# ST25R3916 RFAL

Rust wraps the vendored RFAL C library. Keep the public API safe,
`no_std` and allocation-free. Blocking and async operations share one
implementation. Board integration goes through the platform abstraction.
Check [build.rs](build.rs) before changing bindings or C configuration.

Use `cargo fmt --all --check` and `cargo test --locked`. For features and
cross-compilation follow the [check matrix](.github/workflows/check.yml).
Read the [migration guide](MIGRATION.md) for public API changes.
