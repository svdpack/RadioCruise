# OpenSpec change plan — radio-tray

Linux first, macOS second, Windows last. The first usable build is change 8: a tray player that recovers by itself.
Then the shared parts of the window come first (components, display, icons), and the screens after them. Every
change that adds interface text adds it in all eight languages, and every screen follows the approved
[prototype](../../frontend/radio-tray/mockups.md).

| # | change-id | Title | Depends on | Status |
|---|---|---|---|---|
| 1 | project-foundation | Workspace, ignore rules, config and state contracts, translation files with key check, Memory Bank, technical docs, ADRs, MIT licence | — | todo |
| 2 | publish-preparation | README in English and Ukrainian, removal contact, final private-data check, CI for Ubuntu and macOS compilation | project-foundation | todo |
| 3 | player-mpv-core | mpv child process over JSON IPC that tolerates invalid text, playback states, local test server | project-foundation | todo |
| 4 | playback-recovery | Drop and stall detection, reconnection, reserve addresses, offline state, outage log | player-mpv-core | todo |
| 5 | station-list | Built-in list with schema, icon addresses and "sends titles", generated M3U8, excluded stations, re-check command, weekly update | project-foundation | todo |
| 6 | config-and-library | Saved settings with backup, languages, ordered My stations, library of several lists, user's data that survives updates | station-list | todo |
| 7 | design-assets | Palette, application icon, four tray states, controls, style icons, full flag set with licence notice, language to flag map | project-foundation | todo |
| 8 | linux-tray-app | Ubuntu tray menu with My stations, language switching, volume, single instance, command line, deb package | playback-recovery, config-and-library, design-assets, publish-preparation | todo |
| 9 | station-fallback | Next of My stations as a last resort, setting to turn it off, "Return to", notification, slow retries | linux-tray-app | todo |
| 10 | now-playing | Decoding, XML and cleaning of titles, fallback to show and city, title in the tray menu | player-mpv-core | todo |
| 11 | dot-matrix-display | Own font for all supported languages, three styles, scrolling, reduced motion, screen reader text, load limits | design-assets | todo |
| 12 | ui-components | Window shell, menu, station row, chips, dialogs, forms, empty and error states, checked with German and 200% text | linux-tray-app | todo |
| 13 | player-window | Fixed player block with display, volume and language tabs, My stations list, "Return to" in the row, first run | ui-components, dot-matrix-display, now-playing, station-fallback | todo |
| 14 | station-icons | Loading icons from the stations' sites, safety checks, cache, letters, own file | config-and-library, ui-components | todo |
| 15 | library-ui | Find station in the library with filters, adding, adding by link, 15 s trial | player-window, station-icons | todo |
| 16 | my-stations-ui | Order, removal, station editor, preview of list updates, managing lists and languages | library-ui | todo |
| 17 | playlist-import | Import of M3U, M3U8, PLS, XSPF and our JSON as separate lists, with preview and re-import | library-ui | todo |
| 18 | catalog-client | Radio Browser client, style map, merged queries, cache | project-foundation | todo |
| 19 | catalog-ui | Catalog side of Find station with the same filters and its loading and failure states | catalog-client, library-ui | todo |
| 20 | schedule-engine | Weekly rules, time zones, optional schedule that respects a manual choice | linux-tray-app | todo |
| 21 | schedule-ui | Rule editing, 7-day forecast, warnings, schedule mark in the title bar | schedule-engine, player-window | todo |
| 22 | settings-ui | Settings with display samples, theme and interface language, diagnostics, outage log, transfer of settings | player-window | todo |
| 23 | linux-release | 4-hour soak, sleep and resume, Ubuntu 24.04 and 26.04 packages, translation check, user guide | my-stations-ui, playlist-import, catalog-ui, schedule-ui, settings-ui | todo |
| 24 | macos-app | Menu-bar app, template icons, mpv discovery, ad-hoc signed app and dmg, install steps without an Apple account | linux-release | todo |
| 25 | windows-app | Windows 11 tray app, IPC over named pipe, installer, Windows CI | macos-app | todo |

Notes for the authors of the changes:

- `project-foundation` creates `.gitignore` before its first commit. Local tool and editor folders are untracked now
  and would otherwise be committed.
- `station-list` looks up the icon address of each station by hand, one page per station, and records the page
  and date. The field stays empty for the four stations whose terms object, unless the owner decides otherwise.
- `design-assets` copies files as listed in spec 9.5 and does not redraw them. The watchOS set is not used.

## What only the owner does

These become `Owner gate:`, `Owner action:` or `Owner decision:` tasks inside the changes.

| Change | Task |
|---|---|
| publish-preparation | **decision**: confirm the 11 stations of the public list. It comes this early because their addresses are already in the research documents, which the first push publishes |
| publish-preparation | **action**: create the public repository, tell the GitHub login used in the identifier, read the report of the private-data check, push |
| station-list | **decision**: confirm the list with its icon addresses, above all the four left empty |
| player-window | **gate**: try the player on a real Ubuntu desktop |
| macos-app | **action**: install on a Mac from a local build and from a download, check sound and the menu bar |

The history was recreated and the documents cleaned before the build, so `publish-preparation` only verifies
that. `linux-tray-app` waits for it, because the login fixes the settings folder. Changes 3 to 7 do not wait.

## Milestones

| After | The owner has |
|---|---|
| 2 | a public repository that builds on every push |
| 8 | CHAY, Kiss and the Portuguese stations in the Ubuntu tray, with automatic recovery |
| 9 | the full reliability behaviour from the BRD |
| 13 | the approved player: display, current song, language tabs |
| 19 | the whole library: filters, own stations, imported lists, catalog |
| 23 | the finished Linux version with schedule and settings |
| 24 | the macOS version |
| 25 | the Windows version |

## Dependencies

Order in which the changes can be built:

```mermaid
flowchart LR
  A[project-foundation] --> P[publish-preparation] --> E[linux-tray-app]
  A --> B[player-mpv-core] --> C[playback-recovery] --> E
  A --> S[station-list] --> D[config-and-library] --> E
  A --> G[design-assets] --> E
  E --> F[station-fallback] --> W[player-window]
  B --> N[now-playing] --> W
  G --> Q[dot-matrix-display] --> W
  E --> U[ui-components] --> W
  D --> I[station-icons]
  U --> I
  W --> L[library-ui]
  I --> L
  L --> Y[my-stations-ui] --> R[linux-release]
  L --> X[playlist-import] --> R
  A --> H[catalog-client] --> J[catalog-ui] --> R
  L --> J
  E --> K[schedule-engine] --> V[schedule-ui] --> R
  W --> V
  W --> T[settings-ui] --> R
  R --> M[macos-app] --> O[windows-app]
```
