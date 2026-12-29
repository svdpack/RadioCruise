# Decisions — radio-tray

| ID | Date | Decision | Source | Consequences |
|---|---|---|---|---|
| D-001 | 2026-12-29 | The application is published in a public GitHub repository | Q-001 | checks before the first push; no Apple Developer account, so no notarisation; the first idea of a list outside the repository was replaced by D-016 |
| D-002 | 2026-12-29 | When a station cannot be restored, switch to the next one, in every mode; can be turned off. The schedule never replaces a station picked by hand | Q-002 | overrides §6 of the draft: a manual choice holds until "Return to schedule" |
| D-003 | 2026-12-29 | About 60 s of silence at most before another station starts | Q-003 | covers all retries and reserve addresses of the station |
| D-004 | 2026-12-29 | When nothing plays, try again every 60 s until Stop | Q-004 | overrides the draft, which waits for the user |
| D-005 | 2026-12-29 | No automatic return after a substitute; only "Return to …" | Q-005 | no background checks; one mpv process. Since D-024 it is also in the lost station's row |
| D-006 | 2026-12-29 | One system notification per switch, plus menu and icon | Q-006 | short recoveries go only to the outage log |
| D-007 | 2026-12-29 | European Portuguese is defined by a list compiled by hand | Q-007 | no rule based on country or catalog label |
| D-008 | 2026-12-29 | English and Português (Portugal) ready; any other language can be added as a profile | Q-008 | adding a language is in the menu (D-024) |
| D-009 | 2026-12-29 | The schedule is in version 1, on Linux, before macOS | Q-009 | changes `schedule-engine`, `schedule-ui` |
| D-010 | 2026-12-29 | Manual mode at first launch | Q-010 | prepared rules exist but are off |
| D-011 | 2026-12-29 | 99.7 NOW is removed from the prepared stations | Q-011 | seven stations of the draft remain; D-020 removes one more |
| D-012 | 2026-12-29 | Three Portuguese and two or three English talk stations are added to the list, not to favourites | Q-012 | they are in the library, not in the first My stations (D-024). After D-020: TSF and Renascença; RTÉ Radio 1, Newstalk and WNYC. Antena 1 is left out, so a third Portuguese station is optional |
| D-013 | 2026-12-29 | macOS is built on GitHub runners and accepted on a real Mac; the owner creates the repository and pushes | Q-013 | macOS compiles from the first push; agents never push |
| D-014 | 2026-12-29 | The name is RadioCruise | Q-014 | no serious collision found; identifier `io.github.svdpack.radiocruise`; slug `radio-tray` stays |
| D-015 | 2026-12-29 | The repository is under the MIT licence | Q-016 | mpv stays a separate program and is not bundled |
| D-016 | 2026-12-29 | The station list is published in the application's repository | Q-017 | own directory `stations/`; the application must build and run without it |
| D-017 | 2026-12-29 | The list is built into the application | Q-018 | a new installation plays at once |
| D-018 | 2026-12-29 | Weekly check for a newer list; changes shown and applied after confirmation; can be turned off | Q-019 | one request to GitHub a week; user's data never overwritten |
| D-019 | 2026-12-29 | JSON with a generated M3U8; several lists; the user completes missing data locally | Q-020 | since D-024 all lists form the library. Additions stored apart from the lists and kept through updates; import of M3U, M3U8, PLS, XSPF and JSON |
| D-020 | 2026-12-29 | The published list leaves out Antena 1 and FM104 and includes CHAY, 99.7 DJX and WNYC; other stations live in local lists | Q-021 | 11 stations; local lists are never committed; the owner confirms the contents before publication |
| D-021 | 2026-12-29 | Radio Browser search is in version 1 as a separate "More stations" search | Q-015 | since D-024 it is the catalog side of "Find station"; changes `catalog-client`, `catalog-ui` |
| D-022 | 2026-12-29 | Interface in uk, en, de, fr, es, it, pl and pt-PT; README in English with a Ukrainian version | Q-023 | translation files and a key check from the start; translations not reviewed by speakers |
| D-023 | 2026-12-29 | One public repository with a fresh history, the separate project account `svdpack` as the commit author and all documents, cleared of personal details | Q-022 | done before the build; a check before the first push remains |
| D-024 | 2026-12-29 | The design is approved: prototype 3 with decisions F-01 to F-17 | owner in chat, [feedback.md](../../frontend/radio-tray/feedback.md) | minimal player; library and "My stations" replace favourites; the current song on a dot-matrix display in three styles; spec, brief and plan updated the same day |
| D-025 | 2026-12-29 | The substitute for a lost station is the next one in My stations of the same language, in list order; can be turned off | Q-024 | details D-002; no separate set for switching. A language with one station has no substitute |
| D-026 | 2026-12-29 | The station list holds the address of the icon on the station's official site; no logo files in the repository; letters when there is none; the user can choose a file | Q-025 | the [legal note](../../research/station-list-legal.md#station-icons) finds it acceptable; empty by default for CHAY, Rádio Comercial, Cidade FM and TSF, whose terms object; `tvg-logo` in the generated M3U8; change `station-icons` |
