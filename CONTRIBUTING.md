# Contributing

devload is maintained by one person in their spare time. Small, focused pull requests get merged fastest.

## Bugs

Open an issue with the bug form. Include your devload and macOS versions, what you did, what you expected and what happened. A screenshot helps, but crop anything private (project names, paths).

## Features

devload deliberately does a few things: show which dev project uses memory, and get out of the way. Before you write a feature, open an issue to talk about it. "Show everything Activity Monitor shows" is out of scope.

## Setup

You need macOS 26, Xcode 26 and Rust 1.85 or later. Fork the repo, then:

```sh
git clone https://github.com/<you>/devload.git
cd devload
make test
```

`cbindgen` (`cargo install cbindgen --locked`) is only needed if you change the C ABI.

## Code

- `make test` must pass.
- CI runs Clippy with warnings as errors: `cargo clippy --release --manifest-path core/Cargo.toml --all-targets -- -D warnings`. It runs the Rust tests, a C ABI smoke test and the Swift tests.
- If you change the popover or the icon, run `make snapshots` and attach the before/after PNGs to the pull request. They are drawn from sample data, so they're safe to share.
- If you change the C ABI (`core/src/ffi.rs`), regenerate the header with `make header` and commit it.
- New code comes with tests. To see what the tests cover:
  - Rust, one-time setup: `rustup component add llvm-tools-preview && cargo install cargo-llvm-cov --locked`. Then `cd core && MACOSX_DEPLOYMENT_TARGET=26.0 cargo llvm-cov --summary-only`, and `cargo llvm-cov report --show-missing-lines` for the uncovered lines.
  - Swift: `cd app && swift test --enable-code-coverage`, then `xcrun llvm-cov report .build/debug/DevloadPackageTests.xctest/Contents/MacOS/DevloadPackageTests -instr-profile .build/debug/codecov/default.profdata -ignore-filename-regex='Tests|\.build'`.
- After `make app`, `scripts/check-app.sh` checks the bundle the way CI and the release do (signature, icon, arm64, minimum macOS, a snapshot run).
- The logo lives in `docs/images/logo.svg`. If you change it, run `scripts/make-icon.sh` and commit the new `app/AppIcon.icns`.
- Keep the existing style. Comments say why, not what.
- Use `DEVLOAD_DATA_DIR` for development runs, so your real history isn't touched.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for how the pieces fit.

By contributing, you agree that your contributions are licensed under the [MIT license](LICENSE).

