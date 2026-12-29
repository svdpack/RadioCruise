## Why

The repository holds only documents. The next 24 changes need one buildable workspace, one set of contracts for the
saved settings and the application state, one way to add interface text in eight languages, and one command that
checks everything. Fixing these first keeps later changes from each inventing their own.

Source: [spec](../../../docs/spec/radio-tray/spec.md) sections 4, 7, 8.1, 9.7, 10 and 14; [plan](../../../docs/spec/radio-tray/plan.md) row 1.

## What Changes

- A Rust and TypeScript workspace: pure logic in `crates/radio-core`, a minimal Tauri 2 application in `src-tauri`,
  the window in `ui`, developer commands in `xtask`. Toolchains and dependencies are pinned by files and lock files.
- `Makefile` with `make check` as the only entry point for all checks, and `make doctor`, which names missing tools.
- Contract of the settings, schema version 1: fields, defaults, validation. No reading or writing of files.
- Contract of the state sent to the window: snapshot, change event, error shape and codes. TypeScript types are generated
  from the Rust types.
- Eight translation files used by both the Rust side and the window, with checks for missing, extra and unused keys,
  different placeholders and text written directly in the code.
- Extended `.gitignore`, `.gitattributes`, and the MIT licence of "RadioCruise contributors".
- Memory Bank, product and technical documents, the six ADRs named in spec section 14 and one for the
  translation format, `AGENTS.md` and `CLAUDE.md`.

Not in this change: playback, tray, saving settings, the station list and its schema, the starting contents of My
stations, design assets, the README, CI.

## Capabilities

### New Capabilities

- `configuration`: what the settings contain, their defaults, what is rejected, and the fixed application identity
- `application-state`: the state and errors the window receives, and what the window is allowed to do
- `interface-languages`: the eight interface languages, how one is chosen, and the completeness rules
- `development-checks`: the single command that verifies the project, and what it guarantees

### Modified Capabilities

None. There are no specs yet.

## Impact

- New: `Cargo.toml`, `rust-toolchain.toml`, `package.json`, both lock files, `Makefile`, `LICENSE`, `AGENTS.md`,
  `CLAUDE.md`, `crates/`, `xtask/`, `src-tauri/`, `ui/`, `locales/`, `docs/memory-bank/`, `docs/product/`,
  `docs/technical/`. Changed: `.gitignore`.
- One file is copied from the approved assets, `icon.png`, because Tauri does not compile without it. The rest of the set
  arrives in `design-assets`.
- Building the application on Ubuntu needs system packages that only the owner can install. All
  other work in this change is done before that point.
