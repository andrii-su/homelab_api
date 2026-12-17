# Agent notes: homelab_api

Notes for agents working on this repo. Keep them short and current.

## Build and test

- Rust (toolchain in `rust-toolchain.toml`): `cargo fmt --all -- --check`,
  `cargo clippy --all-targets -- -D warnings`, `cargo test`. CI runs the same
  in `.github/workflows/ci.yml`.

## CI security

Checked with Plumber (`plumber analyze`, getplumber.io; CI config only, not
code or dependency scanning). Default config trusts only `actions/*`,
`github/*`, `docker/*` and a few vendor orgs, or repos with 20k+ stars.

- Use `actions/*` where possible. Rust is installed with a `rustup` run step
  (preinstalled on hosted runners), not `dtolnay/rust-toolchain`, which
  downloads rustup at run time from a mutable URL (Plumber ISSUE-714). Cargo is
  cached with `actions/cache`, not `Swatinem/rust-cache` (not an allowed source).
- Any third-party action you add must be pinned to a full commit SHA with a
  `# vX.Y.Z` comment; Dependabot (`.github/dependabot.yml`) bumps it.
- Every `actions/checkout` sets `persist-credentials: false`. If a job ever
  needs to push, authenticate that push explicitly.
- Every workflow declares `permissions:` (default `contents: read`); grant more
  only at job level, only where needed.
- Repo settings the owner manages in the UI, not files: protect `main`
  (Settings -> Rules, ISSUE-501), protect tags `*` (ISSUE-510).
