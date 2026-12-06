# 0.58.1

## Upgrading from `0.58.0` or earlier

Releases starting with `0.58.1` switch to `.tar.xz` archives and provision pinned Bun `1.4.2` and `@opentui/core` `0.5.12` through the installer instead of embedding them inside every Hya tarball. Because `hya <= 0.58.0` embeds an older installer that only reads `.tar.gz` archives, run the one-line installer once to upgrade:

```sh
curl -fsSL https://hya.ed-aisys.com/install.sh | sh
```

Existing matching `<prefix>/lib/hya/bin/bun` (`1.4.2`) and `@opentui/core` (`0.5.12`) files are reused automatically, and subsequent `hya update` runs reuse both offline without re-downloading them.

## Changes

- **~10x smaller release artifacts via `.tar.xz`, hybrid `-Oz`, and installer runtime provisioning.**
  - Switched unified release archives from `.tar.gz` to single-block `.tar.xz` (reducing the Linux `x86_64` archive from ~79 MiB to ~9.2 MiB) and tightened ABI v3 kit/SDK `.tar.gz` compression.
  - Moved pinned Bun `1.4.2` and `@opentui/core` `0.5.12` native libraries out of the release tarball into SHA-256-verified installer provisioning (`scripts/hya-install.sh`) with airgapped local/mirror overrides (`HYA_BUN_PATH`, `HYA_BUN_RELEASES_URL`, `HYA_OPENTUI_PATH`, `HYA_OPENTUI_TARBALL_URL`) and offline reuse on `hya update`.
  - Pre-bundled `packages/hya-tui-web` static assets, bundled adapters, pruned build-only files and `.jsc` bytecode from staged `lib/hya/` (cutting TUI load CPU time by ~8.7%), and stripped comments/blank lines from staged `.proto` files.
  - Reduced `bin/hya` size via hybrid `opt-level = "z"` (keeping hot crates at `opt-level = 2` and `panic = "unwind"` for ABI v3 FFI isolation), unused SQLite/crate feature trimming, monomorphization and `serde_json`/`sort_unstable` cleanup, and Linux LLD `--icf=all`.
- **Updated Hya branding, Doto wordmark, and social preview.**
  - Refreshed the Hya cat mark, light/dark Doto wordmark SVGs, favicons, and social preview assets across the docs and landing page.
