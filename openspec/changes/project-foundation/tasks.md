Order: groups 1–4 need no system packages. Group 6 needs the result of 5.1.

## 1. Workspace and checks

- [ ] 1.1 Repository files: extend `.gitignore` (keep the existing entries; add `target/`, `node_modules/`, `ui/dist/`, `src-tauri/gen/`, logs, `.env*`, editor and OS files, `/local/` for private station lists), add `.gitattributes` with LF line endings, and `LICENSE` (MIT, 2026, "RadioCruise contributors"). Verify with `git check-ignore` for each kind, and that both lock files are not ignored
- [ ] 1.2 Cargo workspace per design "Layout" and "Versions": `rust-toolchain.toml`, `crates/radio-core` with its `clippy.toml` of disallowed clock, file, network and process calls, `xtask`; package metadata without authors or addresses. Prove the purity rule once by adding a forbidden call, seeing the lint fail, and removing it
- [ ] 1.3 Window project: root `package.json` and `package-lock.json` (Node 24, Vite, TypeScript strict, Biome, Vitest), sources in `ui/`, one passing test, `vite build` to `ui/dist`
- [ ] 1.4 `Makefile` with the targets of design "Checks". `doctor` covers Rust, Node, npm, `pkg-config` modules for WebKitGTK and AppIndicator, and mpv. Verify: without WebKitGTK `make check` fails naming the package, and `make check-core` does not need it

## 2. Contracts

- [ ] 2.1 Settings types in `radio-core`: settings, language, station reference, schedule rule, user's additions, list entry, station, source, list document; defaults and validation per `specs/configuration`. Tests: every scenario of that spec except the build identity, plus a full sample document that survives reading and writing
- [ ] 2.2 State types in `radio-core`: snapshot, wish, playback state, display lines, error with the nine codes and their `retryable` value; a function that builds the first snapshot from the settings. Tests for the JSON names of every enum value and for the first state
- [ ] 2.3 `cargo xtask contracts` writes the TypeScript types to `ui/src/generated/`, `--check` compares in memory; `make contracts` and `make check-core` use them. Test: a changed field makes `--check` fail with a hint to `make contracts`
- [ ] 2.4 State store in `ui/src`: subscribe first, then request the snapshot, drop revisions that are not newer. Vitest with a fake bridge, including a late message and an event that arrives before the first answer

## 3. Translations

- [ ] 3.1 `locales/*.ftl` for the eight languages with the seven texts of line 1 in spec 9.3; translator, `Localized` type, language choice and English fallback in `radio-core`; the first snapshot uses them; the same translator in `ui/src`. One file of sample cases, with plural forms from a test resource, runs in both Rust and Vitest
- [ ] 3.2 `cargo xtask locales` per design "Translations", part of `make check-core`. Tests on small fixture folders: missing, extra, unused and unknown key, different placeholders, text in HTML and in TypeScript, and a clean folder that passes

## 4. Documentation

- [ ] 4.1 `cargo xtask docs` as `make docs-check`: relative and heading links in `docs/`, `openspec/` (without `changes/archive/`, where moved files keep their old links) and root Markdown files, the seven Memory Bank files, the limit of 200 lines for Memory Bank, product and technical documents. Tests on fixtures; existing documents pass
- [ ] 4.2 With the `technical-docs-writer` skill: `docs/technical/shared/documentation-governance.md` first, then `architecture.md`, `api-reference.md` (settings, state, errors), `dev-setup.md` (packages, `make` targets, Node through `nvm use`), and ADRs 0001–0007 from design "Documents". Planned parts are marked as planned and linked
- [ ] 4.3 With the `product-docs-writer` skill, short and linked to the spec: `docs/product/version-roadmap.md`, `feature-catalog.md`, `domain-glossary.md` (library, My stations, substitute, language, list), `prd/version-1.md`
- [ ] 4.4 With the `memory-bank-manager` skill: the seven files of `docs/memory-bank/`, `AGENTS.md` with operational rules only (read the Memory Bank, `make check`, no push, no personal data, saved text in English) and `CLAUDE.md` that includes it. No claim about something that is not built

## 5. System packages

- [ ] 5.1 Owner action: install the packages needed to build the application on Ubuntu: `sudo apt update && sudo apt install libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev mpv`. The first one is needed by group 6; the others by the player, tray and package changes that follow. Check with `make doctor`

## 6. Application shell

- [ ] 6.1 `src-tauri` per design "Application shell": identity from `specs/configuration`, `icon.png` copied unchanged from `docs/research/research-design/Tauri/src-tauri/icons/`, `get_snapshot`, system language, restricted window; `ui/` shows the first display line. Tests with Tauri's mock runtime for the command, and for identity, content policy and permissions read from the configuration files. Start it once and record what the window showed
- [ ] 6.2 Run `make check` twice from a clean copy, the second time without network; `git status` shows no changes made by the checks. Search all new files for home paths, e-mail addresses and names. Run `openspec validate project-foundation --strict`. Record the results in `openspec/changes/project-foundation/report.md`
- [ ] 6.3 Update the Memory Bank and `docs/technical/architecture.md` to the final result, and mark spec.md sections 7, 8.1 and 9.7 `✅ Implemented: project-foundation (contracts only)` and section 14 (ADRs and documentation set) `✅ Implemented: project-foundation`
