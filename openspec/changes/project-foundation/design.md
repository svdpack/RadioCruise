## Context

There is no code. Constraints that shape the approach:

- The repository becomes public: no personal details, e-mail addresses, home paths or machine names in any file,
  including `Cargo.toml` and `package.json` metadata.
- The work is done by agents that start each change from the Memory Bank and one check command.
- The first installable build is change 8, so nothing here has users to migrate. The contracts can still grow, but
  changes 2 to 7 are built on them.
- On the development system (Ubuntu 26.04) the WebKitGTK development package is missing, so `src-tauri` cannot
  compile there until it is installed. Everything else can.

## Goals / Non-Goals

**Goals:**

- Each part can be checked without the parts that need system libraries.
- One definition per contract; the second language gets a generated copy.
- Checks fail for a real reason and never pass by skipping.

**Non-Goals:**

- No interfaces without a user. `Clock`, `AudioBackend`, `ConfigStore` and `StationDirectory` from spec section 4 are
  defined by the changes that first implement them. The architecture document lists which.
- No command names without a handler. Spec 8.1 stays the list; only `get_snapshot` exists here.
- No JSON schema of the station list; `station-list` derives it from the station types defined here.

## Decisions

### Layout

Workspace parts and what each may depend on:

```mermaid
flowchart LR
  subgraph rust["Cargo workspace"]
    core["crates/radio-core: contracts, translations"]
    shell["src-tauri: application"]
    xtask["xtask: developer commands"]
  end
  loc["locales/*.ftl"] --> core
  loc --> ui
  core --> shell
  core --> xtask
  xtask -->|"generates"| gen["ui/src/generated"]
  gen --> ui["ui: window"]
  ui -->|"built files"| shell
```

- `src-tauri` is a workspace member but not a default member. Plain `cargo test` works without WebKitGTK.
- `package.json` is in the root, so the Tauri command line finds both `ui` and `src-tauri`; the sources stay in `ui/`.
- `radio-core` must stay free of network, clock, file and process calls. A `clippy.toml` in that crate disallows the
  standard library entry points for them, so the rule is checked and not only written down. Dependencies that would
  bring them in (`tokio`, `reqwest`, `tauri`) are not allowed there.
- **Alternative**: checks as shell or Node scripts. Rejected: `xtask` can use the real contract types, runs the same on
  macOS and Windows, and `station-list` needs a developer command anyway.

### Versions

`rust-toolchain.toml` pins Rust 1.101.0 with `rustfmt` and `clippy`; `package.json` requires Node 24 and
`package-lock.json` pins the packages. Tauri stays on the **2.x** line (2.13.1, `tauri-build` 2.8.1). The registry already
shows 3.0 alphas as the newest version, so an unqualified `cargo add tauri` would take the wrong one. Biome does formatting
and lint for the window: one tool, and independent of the compiler interface that changed with TypeScript 7.
The tray feature of Tauri is not enabled; `linux-tray-app` chooses the backend by test.

### Settings contract

Types live in `radio-core`; JSON uses camelCase names from the diagram in spec section 7. Points the diagram leaves open:

| Point | Decision | Reason |
|---|---|---|
| `position` of languages and My stations | the order of the JSON array, no number | two sources of order can disagree |
| Reference to a station | one text, `<list id>/<station id>`, split at the first `/` | commands and tray items need one value; ids from foreign playlists may contain `/`, list ids may not |
| List ids | `radiocruise`, `user`, or a UUID for an imported list | fixed names for the two lists that always exist |
| Where stations are kept | in list documents of one shape, never in the settings | a volume change must not rewrite thousands of imported stations; the published list has the same shape |
| Rules | inside their language | as in the diagram; a removed language takes its rules along |
| Unknown field | ignored | a file from a slightly newer version still opens |
| Missing field, except `schemaVersion` | default | |
| Other `schemaVersion` | rejected, nothing changed | an old application must not destroy a newer file |

`schemaVersion` must be raised when a field changes its meaning, or when losing a new field would harm the user.

Defaults: manual mode, volume 35, both automatic starts off, `switchOnFailure` and `checkListUpdates` on, language and
theme from the system, `brand` display, English active, English and Português (Portugal) present with **empty** My
stations. The starting stations are added by a later change together with the station list.

Validation covers what the settings alone can show: version, volume, enum values, unique ids, an existing active
language, well-formed references. Whether a referenced station exists depends on the lists and belongs to
`config-and-library`. Meaning of rules (times, zones, priorities) belongs to `schedule-engine`.

### State contract

The window gets a full snapshot when it opens, then full snapshots in events:

```mermaid
sequenceDiagram
  participant W as Window
  participant C as Controller (Rust)
  W->>C: subscribe to state-changed
  W->>C: get_snapshot
  C-->>W: Snapshot, revision 12
  C--)W: state-changed: Snapshot, revision 13
  Note over W: a revision that is not newer is dropped
```

- `Snapshot` holds: `revision`; the wish (`playing`, `stopped`); the state (`idle`, `connecting`, `playing`, `recovering`,
  `offline`, `exhausted`) with the station reference and, while recovering, the seconds without sound; the lost station
  while a substitute plays; three display lines; volume, mute, mode; the languages with their ordered My stations and
  the active one; the interface language in use.
- The wish is separate from the state, and the display lines are ready texts, both as in spec sections 4 and 5.1. The tray
  and the window therefore cannot say different things.
- Full snapshots instead of partial updates: the state is small, and a lost event cannot leave the window wrong.
- Errors are `{ code, message, retryable }` with the nine codes of spec 8.1. `message` is technical English for diagnostics.
  The interface chooses its text by `code`, so no untranslated sentence reaches the user.
- Later changes add fields. A change that removes or renames one updates the window in the same change.

**TypeScript copy.** `ts-rs` generates it behind a `ts` feature that only `xtask` turns on. `make contracts` writes the files,
`make check` generates them in memory and compares, without git, so uncommitted work can be checked too.
**Alternatives**: types written twice (they drift); a schema as the source (worse Rust types, one more generator).

### Translations

[Project Fluent](https://projectfluent.org/): `locales/<tag>.ftl`, one file for each of the eight languages, built into both sides.

- Ukrainian and Polish have four plural forms. Fluent has them in the file format, with maintained libraries for Rust
  (`fluent-bundle`) and for the window (`@fluent/bundle`).
- **Alternative**: JSON with `{name}` placeholders. Simpler files, but plural rules, fallback and parsing would be ours,
  twice.
- Fluent surrounds inserted values with invisible direction marks. They are **turned off** on both sides, because the text goes
  to native menus and to our own dot font.
- One file of sample cases runs through both implementations and must give equal text.
- In Rust the translator returns its own type, `Localized`, not a plain string. Functions that show text accept only
  that type, with a separate, named way in for outside text such as station names.
- Keys are written in full in the code, never assembled. Otherwise "unused" cannot be decided.
- Choosing a language: exact tag, then the same primary language (`de-AT` gives `de`, `pt-BR` gives `pt-PT`), otherwise
  English. The system language is read in the shell; the choice itself is a pure function.

The first keys are the seven texts of line 1 in spec 9.3, one with a placeholder ("Link 8 s"). They are the only
interface text whose wording is already decided and which this change can show.

`xtask locales` reads the `.ftl` files with the Fluent parser and searches the sources for keys. For the window it also rejects
letters in HTML text, in `title`, `alt`, `placeholder` and `aria-label`, and in literals assigned to them or to
`textContent` in TypeScript. The product name is the one exception. This is a text search, not a proof; review still counts.

### Application shell

One 440 × 580 window that shows the first display line from `get_snapshot`. It proves the whole chain: contract, translation,
command, window. The snapshot comes from the default settings in memory.

Security is set now, because loosening is easy and tightening later is not: no remote pages, a content security
policy of local files only, no global Tauri object, and `get_snapshot` declared in `build.rs` so that every command needs an
explicit permission in the capability file.

### Checks

| Target | Does | Needs WebKitGTK |
|---|---|---|
| `make doctor` | lists tools and packages: found or missing, and for what | no |
| `make setup` | installs the locked npm packages | no |
| `make check-core` | format, lint, types, tests, contracts, translations, documents | no |
| `make check-shell` | builds the window, then lints and tests `src-tauri` | yes |
| `make check` | both | yes |
| `make docs-check` | documents only; the documentation workflow calls it by this name | no |
| `make contracts`, `make fmt` | rewrite generated types, formatting | no |

If a tool is missing, the target fails with its name and points to `make doctor`. There is no "skipped" result.

### Documents

- The Memory Bank has the seven files and limits of its skill. It describes only what exists after this change; plans are links.
- `docs/technical/shared/documentation-governance.md` is short and project-specific. It says where facts live here: decisions in
  `docs/spec/radio-tray/decisions.md`, change status in `plan.md`. The documentation skills assume other places.
- ADRs give the reason and the alternatives and link to spec sections; they do not repeat them.

| ADR | Decision |
|---|---|
| 0001 | Rust, Tauri 2, mpv as a child process over JSON IPC |
| 0002 | Radio Browser as the catalog, not onlineradiobox |
| 0003 | recovery ladder, changing station last |
| 0004 | station list: JSON with a generated M3U8, own directory in the repository |
| 0005 | station icons as addresses, no logo files |
| 0006 | dot-matrix display with its own font |
| 0007 | Fluent files shared by Rust and the window |

## Risks / Trade-offs

- [Later changes cannot start until the packages are installed: an open owner action keeps dependent changes closed]
  → one command with all packages known to be needed up to change 8, asked for as early as possible.
- [The contract is guessed wrong before there is behaviour] → only what the spec already states; fields are added by the
  change that fills them.
- [Agent-made translations are wrong] → known and accepted (D-022); the checks cover completeness, not quality.
- [The search for hard-coded text misses cases or reports false ones] → fixtures for both; exceptions are listed by
  name in one place.
- [macOS is not compiled here] → no Linux-only code outside a `cfg`; `publish-preparation` compiles it in CI.
- [`icon.png` is copied before `design-assets`] → the same unchanged file at its final path, so that change only adds the rest.
