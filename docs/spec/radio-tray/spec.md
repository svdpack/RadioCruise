# RadioCruise — technical specification

Status: 2026-12-29, all answers to Q-001–Q-025 and the approved design (D-024) applied. Decisions are in
[decisions.md](decisions.md); there are no open questions.

The application is called **RadioCruise**. `radio-tray` remains the slug of this feature and its folders.

Inputs: [BRD](brd.md) (authoritative) and the owner's
[research draft](../../research/radio-tray-spec.md) ("the draft"; § numbers refer to it). Whatever the
draft states and this file does not contradict stays valid; details are linked, not repeated.

Terms: the **library** is everything that can be added; **My stations** is the ordered list of what the user
listens to in one language; a **substitute** is the station that plays because the chosen one was lost.

## 1. Goal

A small desktop radio in the system tray that keeps playing while the user works, for immersion in
English and European Portuguese. In order of importance:

1. **It keeps playing.** A dropped stream recovers by itself; changing station is the last resort.
2. **Language first.** Stations are organised by broadcast language, and switching language takes one
   action.
3. **Easy to find stations**, by language, then country and style.
4. **Nothing in the way.** One small player shows what is playing now; everything else is one menu away.

Order of platforms: Ubuntu, then macOS, then Windows at the very end.

## 2. Scope

**In:** tray control; a small player window with a dot-matrix display, the current song and language tabs; reliable
playback; a library from a list compiled by hand, imported lists, own addresses and Radio Browser, with filters by
language, country and style; My stations for each language; station icons from the stations' sites; an interface in
eight languages; an optional weekly schedule; settings and diagnostics; packages for Ubuntu, macOS and Windows; a
public GitHub repository under MIT.

**Out of this version** (§8 of the draft): accounts, sync, own server, telemetry, recording,
transcription, listening history, mobile, automatic language detection, automatic import of programme
schedules, MPRIS and media keys. Also logo files in the repository, a history of songs, a watch application, a bundled
mpv, macOS notarisation, publication in application stores, and professional review of translations.

### Where the BRD changes the draft

| Topic | Draft | This specification |
|---|---|---|
| Windows | in CI from the start | the last change in the plan; before that, only portable code boundaries |
| Finding stations | search by typed text, "no empty listing of the whole world" | browsing by language, country and style, with text search as an extra |
| Favourites | chosen stations of a profile, with a default station | an ordered "My stations" for each language; the first one is the default (D-024) |
| Window | settings with tabs | a player first, one menu for the rest (D-024) |
| Prepared stations | 8 stations, no addresses | a built-in list of 11 with checked addresses; without 99.7 NOW and FM104 (D-011, D-012, D-020) |
| Interface language | Ukrainian first | eight languages from the start (D-022) |
| Times in forecasts | shown in one fixed zone | shown in the computer's time zone |
| Schedule | Auto mode from the first launch | an optional extra, off by default (D-009, D-010) |
| Station picked by hand while the schedule is on | holds until the next scheduled change | holds until the user returns to the schedule (D-002) |
| End of stream | no separate rule | for live radio a clean end is a failure and triggers recovery |
| First retry | after 2 s | immediately, then 2, 5 and 15 s |
| Changing station on failure | only in Auto mode, from the default station | in every mode, to the next one in My stations; can be turned off (D-002, D-025) |
| Everything failed | wait for the user or the network | try every 60 s until Stop (D-004) |

## 3. Current state

There is no application code. The project has the BRD, the draft, a presets file, the approved clickable
[prototype](../../frontend/radio-tray/mockups.md) with its icon set, and the owner's
[palette and application icon](../../research/research-design/README.md). Research done for this specification:

| Note | Main result |
|---|---|
| [onlineradiobox.md](../../research/onlineradiobox.md) | has streams, languages and genres, but its terms forbid copying and other players: link only |
| [station-catalog.md](../../research/station-catalog.md) | Radio Browser: ~19,000 working English entries and 552 in Portugal; it cannot separate European from Brazilian Portuguese |
| [chay-playback-stops.md](../../research/chay-playback-stops.md) | the stop was not reproduced in 14 minutes; the page's script does not handle a clean end or a stall |
| [station-sources.md](../../research/station-sources.md) | 7 of the 8 stations in the draft play when tested from Portugal; five talk stations checked as well |
| [stack-check.md](../../research/stack-check.md) | the draft's stack holds; free macOS runners for public repositories; what macOS asks for without an Apple account |
| [station-list-legal.md](../../research/station-list-legal.md) | linking to official open streams, and to icons on the stations' sites, is low risk in the EU; foreign stations are the weak point; not legal advice |
| [playlist-format.md](../../research/playlist-format.md) | common playlists carry no metadata in a standard way; hence JSON plus a generated M3U8 |
| [release-preparation.md](../../research/release-preparation.md) | no serious collision for the name; checks before the first push |

## 4. Architecture

Rust with Tauri 2; mpv as a child process controlled over JSON IPC; the window in TypeScript, HTML and
CSS without a UI framework (§2 of the draft). One controller owns all state. The tray, the window,
command-line arguments and OS events only send it commands.

Components and dependencies:

```mermaid
flowchart TB
  subgraph shell["src-tauri: OS shell"]
    tray["tray"]
    win["window (WebView, on demand)"]
    cli["second-launch arguments"]
    plat["platform: sleep, network, autostart, notifications"]
    ctl["controller"]
    player["player/mpv"]
    cat["catalog/radio_browser"]
    list["library: station lists and playlist import"]
    icons["station icons: load, check, cache"]
    store["storage"]
  end
  subgraph core["crates/radio-core: pure logic"]
    fsm["playback state machine"]
    rec["recovery policy"]
    sched["schedule"]
    cls["language and style classification"]
    title["title decoding and cleaning"]
  end
  tray --> ctl
  win --> ctl
  cli --> ctl
  plat --> ctl
  ctl --> fsm
  ctl --> rec
  ctl --> sched
  ctl --> player
  ctl --> cat
  ctl --> store
  ctl --> list
  ctl --> icons
  ctl --> title
  list --> cls
  cat --> cls
  player --> mpv(["mpv process"])
  mpv --> radio(["station stream"])
  cat --> rb(["Radio Browser API"])
  list --> pub(["newer built-in list on GitHub"])
  icons --> site(["the station's own site"])
```

- `radio-core` has no network, clock or OS calls. The interfaces `Clock`, `AudioBackend`,
  `StationDirectory` and `ConfigStore` make it testable without the internet.
- The window draws; it decides nothing. The display's font and scrolling live there, its three lines come from the
  controller, so the tray and the window always say the same.
- Playback, timers and recovery live in Rust. Closing the window frees the WebView and changes nothing
  in playback.
- Platform differences stay behind `platform`; Windows gets an implementation only in its own change.

## 5. Playback and recovery

This section is the core of the product.

### 5.1 States

The user's wish (`playing` or `stopped`) is stored separately from the actual state:

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Connecting: play
  Connecting --> Playing: audio is progressing
  Connecting --> Recovering: error or 12 s without sound
  Playing --> Recovering: end of stream, error or stall
  Recovering --> Connecting: next attempt
  Recovering --> Offline: no network
  Offline --> Connecting: network is back
  Recovering --> Exhausted: every address failed
  Exhausted --> Connecting: slow retry
  Playing --> Idle: stop
  Connecting --> Idle: stop
  Recovering --> Idle: stop
  Offline --> Idle: stop
  Exhausted --> Idle: stop
```

`Playing` means that audio really advances (`playback-restart`, then a growing `audio-pts`), not that
the server answered 200.

### 5.2 What counts as a failure

| Signal from mpv | Kind | Reaction |
|---|---|---|
| `end-file`, `reason: eof` | dropped | recover |
| `end-file`, `reason: error`, network or 5xx | temporary | recover |
| HTTP 403, 404, 410, 451 (read from log messages) | address refused | skip to the next address, no repeats |
| `unrecognized file format` | not audio | skip to the next address |
| no `audio-pts` progress for 20 s, or `paused-for-cache` that long | stall | reload |
| mpv process exited | player crash | restart mpv, then reload |
| name resolution fails for the station **and** for the catalog host | offline | wait for the network; do not blame the station |

### 5.3 Recovery ladder

1. **Inside mpv**: FFmpeg reconnection with a small buffer. A short drop should not be heard. Confirmed
   only for MP3 on a local server; AAC, HLS and redirects are tested in `playback-recovery`.
2. **Same address again**: immediately, then after 2, 5 and 15 s. Always the stored address, because
   redirect targets carry session identifiers.
3. **Another address of the same station.** Steps 1–3 together take at most 60 s from the moment the sound
   stops (D-003).
4. **The next station** in My stations of the same language, in list order from the lost one and wrapping around, one
   pass (D-002, D-025). If the lost station is not in the list, for example one played by the schedule, it starts with
   the first. This applies in every mode. It can be turned off in settings; then step 5 follows directly.
5. **Nothing works**: a visible error, and a new attempt every 60 s until Stop (D-004). Each attempt starts
   with the user's own station, then the others in My stations if switching is allowed. With only one station in the
   list this step follows step 3 directly.

A substitute is never in another language.

**After a switch** there is one system notification, and the display, the menu and the icon show the substitute (D-006).
"Return to <station>" is offered in three places: the lost station's row in the list, the tray menu, and the
notification where the system supports buttons in it. The application never returns by itself and does not check
the original in the background (D-005). The offer disappears when the user picks a station or changes language.
**Stop** also ends it, and the next Play starts the user's own station. If the returned station fails again, the
ladder starts over.

Recovery after a clean close by the server:

```mermaid
sequenceDiagram
  participant U as User
  participant C as Controller
  participant M as mpv
  participant S as Station
  U->>C: Play
  C->>M: loadfile (stored address), generation 7
  M->>S: GET stream
  S-->>M: audio
  M-->>C: playback-restart, audio-pts grows
  Note over C: Playing
  S--xM: connection closed
  M->>S: reconnect (FFmpeg layer)
  S--xM: refused
  M-->>C: end-file, reason eof
  Note over C: Recovering, outage logged
  C->>M: loadfile (stored address), generation 8
  M->>S: GET stream
  S-->>M: audio
  M-->>C: playback-restart
  Note over C: Playing, outage closed with its duration
```

### 5.4 Invariants

- **Stop always wins**: it cancels retries, trials and switches. A late success of an old session
  must not start sound.
- Every play command has a generation number; events from older generations are ignored.
- At most one mpv process exists, as in §6 of the draft.
- **The schedule never replaces a station the user picked by hand.** It takes over again only through
  "Return to schedule" (D-002). Turning the schedule on changes nothing that is playing: it, too, waits for "Return to
  schedule".
- Changing volume, mute, My stations' order, an icon, the station's name or an unrelated setting never reconnects.
- After sleep or a clock change the state is recalculated; missed schedule slots are not replayed.
- mpv is started without a shell, with the flags from §6 of the draft, and with its IPC endpoint
  accessible only to the current user. It never outlives the application.

### 5.5 Outage log

Local, capped at 500 entries: start time, station, address without its query string, failure kind,
recovery step, duration. It is shown in Diagnostics and is diagnostic data, not a listening history. It
answers what the web player could not: how often CHAY drops, and why.

## 6. Library, My stations, languages and styles

There are two levels and nothing between them (F-01):

- **Library**: everything that can be added. It is seen only while looking for a station.
- **My stations**: for each language, an ordered list of what the user listens to, about 10. The main screen, the
  tray menu, next and previous, and the replacement of a lost station work only with this list. There is no
  "favourite" mark and no separate set for automatic switching.

### 6.1 The library

| Part | Where it comes from | Can be edited |
|---|---|---|
| **RadioCruise** | built into the application and published in its repository | not directly; the user's data lies on top |
| **Imported lists** | files of the user's choice (6.6), any number | same |
| **Added by the user** | direct addresses, and stations added from the catalog | freely |

The catalog (Radio Browser) is searched on request and is not stored; a station joins the library when it is added.

- Lists can be renamed, switched off or removed; the built-in one can only be switched off. If a list goes away, the
  user is asked whether its stations that are in My stations stay (as "added by the user") or go too.
- **Missing data is filled in by the user**: name, language, country, city, time zone, styles, homepage, icon and
  reserve addresses, for any station (D-019).
- **The user's data survives updates.** It is stored apart from the list, tied to the list and the station, and wins
  over the list's own value. Importing a newer version of the same file keeps it too: stations are matched by id,
  or by address if there is no id.
- User lists stay on the user's computer. They are never committed to the repository or sent anywhere.

### 6.2 My stations

- Order matters: next, previous and the replacement of a lost station follow it. It is changed by dragging, by
  buttons and from the keyboard. There is no fixed limit; a longer list scrolls.
- The same station may be in My stations of several languages.
- **First start**: English has Fresh 93.1 and Kiss FM; Português (Portugal) has Cidade FM, Rádio Comercial and RFM,
  as in the draft, with the draft's default station first. Other stations, the talk ones included, wait in the
  library (D-012).
- **Changing language**: if the station playing now is also in the other list, it goes on. Otherwise the station last
  heard in that language starts, or the first one. If nothing was playing, only the selection changes. If the
  list is empty, sound stops and the screen offers "Find station" (§6 of the draft).
- "Add" in the library or the catalog, and adding by link, put a station into My stations of the chosen language.
- Removing a station leaves it in the library. If schedule rules use it, they are shown first. Choosing a language in
  the library decides only where "Add" puts a station; it does not touch playback.

### 6.3 The built-in list

Compiled by hand; the only source that states European Portuguese (D-007).

- **Place**: its own directory `stations/` in the application's repository (D-016), nothing else in it. The
  application must build and run when the list is empty, so a complaint can be met by removing that part.
- **Content** (D-020), 11 stations: Fresh 93.1 CHAY-FM, Kiss FM Algarve, Rádio Comercial, Cidade FM, RFM and
  99.7 DJX from the draft; the talk stations TSF, Renascença, RTÉ Radio 1, Newstalk and WNYC. Not included:
  Antena 1 and FM104, whose terms conflict with such a list. A user can add them personally. The owner
  confirms the final contents before publication. Checked addresses:
  [station-sources.json](../../research/station-sources.json).
- **Each entry**: id, name, language with region, country, city, time zone, styles, homepage, ordered
  addresses with codec, bitrate and "sends titles: yes or no", where the address was found, date of the last check,
  and optionally the address of the icon (6.5).
- **Format** (D-019): one JSON file with a schema, and an M3U8 generated from it for other players.
- **Built in** (D-017), so a new installation plays at once.
- **Updates** (D-018): once a week the application asks GitHub for a newer version, shows the changes and
  applies them after confirmation. The check can be turned off. My stations are never changed by an update: if a
  station was removed from the list, the user is offered to keep it as "added by the user".
- **Rules** of the [legal note](../../research/station-list-legal.md) apply. A "do not add again" file holds
  names without addresses, and the build fails if the list contains one of them.

### 6.4 Languages, catalog and filters

A language here is one the user listens to, that is, the language of the presenters (§4 of the draft, where it is
called a profile). English and Português (Portugal) are ready; any other can be added in the menu (D-008).

- **Português (Portugal)** offers only stations marked `pt-PT` in a list or by the user. Nothing is offered there
  because of its country or a catalog label (D-007).
- **"Find station"** is one screen with a switch: library or catalog (D-021). Both have text search and filters by
  language, country and style; several countries or styles can be chosen at once.
- The catalog lists only entries whose last check there succeeded, sorted by popularity (`clickcount`). It shows the
  catalog's own language and country. For Portuguese it says that European and Brazilian are not separated and that
  the flag shows the country. Adding a station to Português (Portugal) is the user's decision and marks it so
  locally. A station counts as "checked" after it has really played here.
- **Trial** plays up to 15 s. There is one player process, so the broadcast pauses and comes back afterwards.
- **Styles**: 18 groups and "No style", exactly the 19 icons of the set: news, talk, pop, hits, rock, classical, jazz,
  electronic, dance, hip-hop, folk, retro, world, sport, culture, kids, faith, local. One data file maps catalog
  tags to them; a station may have several, and rows show the first two. Stations without a known tag are in "No
  style" and counted, because 31–41% of catalog entries have none.

### 6.5 Station icons

The list holds the **address** of the icon on the station's official site; no logo file is ever in the repository
(D-026). Legal basis and conditions: [station-list-legal.md](../../research/station-list-legal.md#station-icons).

- **Which address**: only an icon the station's own page declares for other software (`rel="icon"`,
  `apple-touch-icon`, web manifest). The list also records the page and the date. By default the field is empty for
  CHAY, Rádio Comercial, Cidade FM and TSF, whose terms object; the owner may decide otherwise when confirming the
  list.
- **Which icon is shown**: the user's own file; else the cached icon from the address; else letters on a colour
  derived from the station id. The letters are always the first thing drawn, so rows never wait or jump.
- **When it is requested**: for My stations, and for rows of the built-in list when they are on screen. Never for
  search results in the catalog or for imported stations that were only previewed. "Refresh from site" in the
  editor reads the icon the homepage declares.
- **How**: by the Rust side, HTTPS only, to the address on the station's site, without cookies, referrer or anything
  about the user. The site sees the computer's IP address, as it does when the station plays; the README says so. At
  most 3 redirects, 5 s and 512 KB. Private, loopback and link-local addresses are refused after name resolution and
  after every redirect.
- **What is accepted**: PNG, JPEG, WebP, ICO and SVG, recognised by content and not by name; at most 4 million
  pixels. Everything is turned into a 96 × 96 PNG first. An SVG is drawn by a library with scripts, external
  references and embedded files off. The window never receives the original or the address.
- **Cache**: in the cache folder, renewed after 30 days, deleted with the station, not exported. A failure keeps the old
  icon or the letters and is tried again after 24 h. A refusal (403, 451) is not worked around.

### 6.6 Import and addresses

- Import: our JSON, M3U/M3U8, PLS and XSPF, each file as a list of its own in the library. Nothing is added to My
  stations by itself. Missing fields stay empty. Stations without a language are shown together, so the user can set
  it for all or one by one.
- The application parses the file itself and passes only single addresses to mpv.
- A developer command re-checks all stream and icon addresses of a list, notes which streams send titles, and prints a
  report. Builds and tests never need the internet. Address rules (HTTPS preferred, HTTP with a warning, no local
  files or credentials) follow §6 of the draft.
- HTTP 403 or 451 is shown as "not available here". There is no way round it in the application.

## 7. Data

Versioned JSON in the user's config directory, written atomically with one backup; the catalog and icon caches are
separate and disposable (§7 of the draft). The draft's schema is extended with fields marked *new*.

Configuration model:

```mermaid
erDiagram
  CONFIG ||--o{ LANGUAGE : "listens to"
  CONFIG ||--o{ STATION_LIST : "library"
  STATION_LIST ||--o{ STATION : contains
  STATION ||--o{ SOURCE : "ordered"
  STATION ||--o| USER_EDIT : "completed by"
  LANGUAGE ||--o{ MY_STATION : "ordered"
  MY_STATION }o--|| STATION : "refers to"
  LANGUAGE ||--o{ RULE : schedule
  RULE }o--|| STATION : plays
  CONFIG {
    int schemaVersion
    string activeLanguageId
    string mode "manual (default) or schedule"
    int volume
    bool playOnLaunch
    bool launchAtLogin
    bool switchOnFailure "new, default true"
    bool checkListUpdates "new, default true"
    string uiLanguage "new: system by default"
    string theme "new: system, light or dark"
    string displayStyle "new: brand, amber or lcd"
    string mpvPath "new, optional"
  }
  LANGUAGE {
    string id "language tag, for example pt-PT"
    string label
    int position "new: order of the tabs"
    string lastStationId "new"
  }
  MY_STATION {
    string stationId "new: list id and station id"
    int position "new: order for next and for a lost station"
  }
  STATION_LIST {
    string id "new"
    string name
    string kind "built-in, imported or user"
    string version
    bool enabled
  }
  USER_EDIT {
    string stationId "new: list id and station id"
    json fields "only the values the user set"
    string iconFile "new: the user's own picture"
  }
  STATION {
    string id
    string name
    string country
    string city
    string zone
    list languages
    string languageOrigin "new: list, catalog or user"
    list styles "new"
    string homepage
    string iconUrl "new, optional"
    string iconFoundAt "new: page that declares it"
    string reference
  }
  SOURCE {
    string url
    string origin "broadcaster, radio-browser, manual"
    string foundAt "new: page that gives the address"
    int bitrateKbps "new"
    string titles "new: yes, no or unknown"
    string stationUuid
    string codec
    bool hls
    datetime checkedAt
    string status
  }
  RULE {
    string id
    list days
    string zone
    string start
    string end
    int priority
    bool enabled
  }
```

There is nothing to migrate: this is schema version 1. Later versions need a migration with a backup.
The draft's presets file is converted once, by hand, into the built-in list, the first My stations and the prepared
schedule rules: its `favorites` become My stations, with `defaultStationId` first. Outside its rules the schedule
plays the first station of My stations. No rule depends on a station left out.

## 8. Interfaces

### 8.1 Window and tray to controller (Tauri commands)

| Command | Purpose |
|---|---|
| `get_snapshot` | full state for a newly opened window |
| `play`, `stop`, `play_station(id)`, `next`, `previous` | playback |
| `set_volume(0–100)`, `set_mute(bool)` | sound; no reconnect |
| `set_language(id)`, `add_language(tag)`, `remove_language(id)`, `move_language(id, position)` | languages |
| `set_schedule(on)`, `return_to_schedule` | schedule |
| `return_to_station` | back to the station a substitute replaced |
| `trial(url)`, `cancel_trial` | up to 15 s of preview |
| `library_search(language?, countries, styles, text?)` | stations of all enabled lists |
| `catalog_search(language, countries, styles, text?, page)`, `catalog_facets(language)` | one page of results; countries and styles with counts |
| `add_my_station(language, station)`, `remove_my_station`, `move_my_station(language, station, position)` | My stations; adding from the catalog also puts the station in the library |
| `save_station`, `delete_station`, `edit_station(id, fields)`, `reset_station(id)` | the user's own stations and data on top of any list |
| `refresh_icon(id)`, `set_icon_file(id, file?)` | station icon |
| `save_rule`, `delete_rule`, `forecast(days)` | schedule |
| `get_lists`, `rename_list`, `enable_list`, `remove_list` | parts of the library |
| `check_list_update`, `apply_list_update` | the built-in list |
| `preview_playlist(file)`, `import_playlist` | a file as a new list, or a newer version of an imported one |
| `set_settings(fields)` | the values in CONFIG; validated |
| `export_config`, `preview_import`, `apply_import` | transfer of settings |
| `get_diagnostics` | mpv, tray, catalog, outage log |

Events to the window: `state-changed`, `now-playing-changed`, `icon-changed`, `config-changed`, `catalog-updated`.
Errors: `{ code, message, retryable }`, with codes such as `mpv_missing`, `offline`,
`address_refused`, `not_audio`, `catalog_unavailable`, `list_unavailable`, `icon_unavailable`, `invalid_playlist`,
`invalid_config`.

### 8.2 Command line

`--toggle`, `--stop`, `--next`, `--previous`, `--language <id>`, `--settings` go to the running instance;
unknown arguments are rejected (§3 of the draft, where the language is `--profile`). They can be bound to system
shortcuts, including on Wayland.

### 8.3 Radio Browser, list updates and icons

| Call | Use |
|---|---|
| SRV `_api._tcp.radio-browser.info` | server list, shuffled; up to 2 further servers on failure |
| `/json/stations/search` | one page: language, `countrycode`, `tag`, `name`, `hidebroken=true`, `order=clickcount`, `reverse=true`, `limit`, `offset` |
| `/json/stations/byuuid` | refresh addresses of a saved station |
| `/json/url/{uuid}` | click count, only with the user's consent (§5 of the draft) |

Several countries or a style group need several queries, merged by `stationuuid`: at most 12 per search, the most
common tags first; above that the user is asked to narrow the search. Requests time out after 5 s;
results are cached on disk for 24 h and older ones are shown with their date when the catalog is down. The
User-Agent is the application name and version, nothing about the user.

The newer list is one HTTPS file from the public repository. It is accepted only if it fits the schema and has a
higher version. GitHub sees the computer's IP address; nothing else is sent. Icons: 6.5.

## 9. Interface

**Assessment: `complex`.** The design is approved (D-024): [prototype](../../frontend/radio-tray/mockups.md),
decisions in [feedback.md](../../frontend/radio-tray/feedback.md). It decides how things look and are worded;
this document decides how they behave. The [design brief](../../frontend/radio-tray/design-brief.md) keeps the
constraints that still apply.

### 9.1 Screens

The window opens on the player, 440 × 580 px. Everything else opens from one menu and has a way back:

| Menu group | Opens |
|---|---|
| Adding | Find station (library, catalog) · Add by link · Import list |
| What I listen to | My stations (order, editing, removal, update of the built-in list) · Languages |
| Other | Schedule · Settings (with diagnostics) |

**The main screen** has only the player block and the list of My stations. No search, no adding, no settings.

- **The player block** contains: title bar with the menu button; the display; the volume, vertical, beside the display
  and as high as it; under them previous, play or stop, and next on the left and the language tabs on the right,
  joined to the list. It is 238 px high at normal text size and **has the same size and position in every state**.
- **Language tabs** are flags. Seven fit at 440 px; more scroll sideways, with the chosen one always visible.
- **The list** is quiet: icon, name, style icons and country flag. The current station is marked.
- **"Return to"** stands in the lost station's own row while a substitute plays.
- If no tray exists, the window works as the whole player.
- **First run**: choose the languages, English and Português (Portugal) preselected, then start listening. It also has
  states for missing mpv and no network.

### 9.2 What is playing now

The display, the tray menu and the substitute's notification show the song or programme, if the station sends it.

Observed on 2026-12-29 ([table](../../frontend/radio-tray/feedback.md)): plain text with stray characters (CHAY),
clean "artist - title" (Kiss), XML with artist, title, show and presenter (Rádio Comercial, Cidade FM on their
Icecast address), text that is not UTF-8 (TSF), an empty title (Newstalk, WNYC), nothing at all (four stations).

1. **Read bytes, not text.** mpv does not convert titles that arrive during playback and says its JSON may then be
   invalid UTF-8 (manual of mpv 0.41, "UTF-8" and `--metadata-codepage`). One bad title must never break the
   connection to mpv.
2. **Decode**: UTF-8 if valid, otherwise Windows-1252; a list entry may name another character set. Limit 4 KB.
3. **XML**, if the text begins with `<`: artist, title, show and presenter are taken; no DTD, entities or external
   references. If it cannot be read there is no title; markup is never shown.
4. **Clean**: normalise, remove control, zero-width and direction-changing characters, collapse spaces, strip
   punctuation left at the ends (`. - ~ * |`), split "artist - title" at the first " - ", cut at 200 characters.
5. **Treat as missing**: empty text, only punctuation, an address, or the station's own name.
6. **Fallback**: song → show → city and country. The line is never empty and nothing moves.

A title belongs to one connection: it is cleared when the station or address changes, when the station sends an
empty one, and when playback stops. Titles are not stored, logged or sent.

**They are untrusted text** from a stranger's server: shown only as text, never as markup, a link or a command, and
with the menu's special characters escaped.

**HLS and Icecast addresses of one station.** Bauer's HLS addresses sent no titles, its Icecast ones did. If both
pass the check, the list puts the one with titles first. The application does not change address, or open a second
connection, to get titles. While it plays a reserve address without them, the display shows the city. The titles come
back at the next normal connection.

### 9.3 The display

A dot-matrix display like a car radio, with three lines and the computer's clock at the right of the first:

| State | Line 1 | Line 2 | Line 3 | Tray icon |
|---|---|---|---|---|
| playing | On air | station | song, show or city | playing |
| connecting | Connecting | station | city | reconnecting |
| recovering | Link 8 s | station | "Restoring. Next: …", or "Restoring" when switching is off | reconnecting |
| substitute | Substitute | the substitute | "Instead of …", then the song | playing |
| offline | No network | station | starts when the network is back | problem |
| nothing works | Not playing | station | trying again every 60 s | problem |
| stopped | Stopped | station, dimmed | city | stopped |

- **Three styles**, chosen in Settings with samples: brand (default), amber, LCD (D-024, F-13). They do not depend on
  the light or dark theme.
- **Our own font**: capitals 5 × 7 dots, two rows above for accents and one below for tails. Accented letters are
  composed from a base letter and a mark. It covers all eight interface languages, other languages in Latin script,
  other Cyrillic letters and Greek capitals, digits and common punctuation. The prototype's font still lacks Æ Œ Ø Đ
  Ð Þ, Ő Ű, Ș Ț, ¿ ¡, quotation marks, some symbols, Cyrillic letters outside Ukrainian, and all Greek. Capitals are
  made by the rules of the station's language (ß becomes SS).
- **A script the font does not have** (Arabic, Hindi, Chinese, …): the whole line is drawn in the system font, in the
  same place and colour, with the right direction and joined letters. Never a row of question marks. An unknown
  symbol in an otherwise readable line is left out.
- **Scrolling**: only a line that does not fit moves, after a pause of about 2 s, in a loop. Station names scroll too.
- **Reduced motion**: with that system setting the line changes by pages every 4 s instead of moving.
- **Screen readers** get an ordinary text with the same three lines, in normal case. It is announced when the state,
  station or song changes, not for the seconds of a lost connection or for scrolling. The canvas is hidden from them.
- **Low load**: the display redraws only what changed. With nothing to scroll it wakes once a minute for the clock.
  While the window is hidden or minimised its timers stop; a closed window has no WebView at all.

### 9.4 Icons and flags

- **One set in the repository**, from [icons/](../../frontend/radio-tray/icons/): 33 controls, 19 styles, 4 tray
  states, all in the colour of the text. New icons are added to the set, not drawn inside a screen.
- **Flags**: the 12 drawn ones do not cover the catalog, so the build takes all flags from
  [country-flag-icons](https://gitlab.com/catamphetamine/country-flag-icons) 1.6.22 (MIT, 3:2 like ours, 265 flags,
  177 KB as SVG, no scripts or external links). It covers 235 of the catalog's 236 country codes; "UN", with 2
  stations, gets a neutral globe. One source keeps them alike. The MIT text goes into the third-party notices; the
  files are fixed in the repository at that version.
  Alternative considered: [flag-icons](https://github.com/lipis/flag-icons) (MIT, all 236 codes), 2.1 MB and 4:3.
- **A flag in a station row means its country. A flag in a language tab stands for the language.** The mapping is one
  data file: the region of the tag if it has one (`pt-PT` → Portugal, `pt-BR` → Brazil, `en-US` → USA); otherwise a
  fixed table (`en` → United Kingdom, `uk` → Ukraine, `el` → Greece). A language of many countries or of none (Arabic,
  Catalan, Swahili) gets the language icon with its code, for example "AR". Two tabs with the same flag also show their codes.
- **A flag or style icon never stands alone**: it has a tooltip and an accessible name in the interface language, and
  menus, filters and the editor show the name beside it.

### 9.5 Colours and files

The owner's palette and application icon are used unchanged (F-11). They move into the project in
`design-assets`; from then on the project's copy counts and `docs/` keeps the approved snapshot.

| From `docs/` | To | Use |
|---|---|---|
| `research/research-design/Colors/RadioCruise-colors.css` | `ui/src/styles/colors.css` | all `--rc-*` tokens; no other colours in the code except the three display styles |
| `research/research-design/Tauri/src-tauri/icons/` | `src-tauri/icons/` | application icon on every platform |
| `research/research-design/Linux/hicolor/` | `packaging/linux/hicolor/` | launcher icon in the `.deb` |
| `research/research-design/Tray/`, `macOS/RadioCruiseTemplate*` | `src-tauri/icons/tray/` | base mark for the tray |
| `frontend/radio-tray/icons/tray/` | `src-tauri/icons/tray/` | four states; rendered once in black, white and as a macOS template at the needed sizes |
| `frontend/radio-tray/icons/ui/`, `styles/` | `ui/src/icons/` | controls and styles |
| `research/research-design/Master/` | stays | source of the application icon |

The watchOS set is not used: a watch application is outside this project.

### 9.6 Tray menu

Native, only text, in this order:

1. Station with its state · song or show · "Return to …" while a substitute plays · Listen or Stop · "Return to
   schedule" when it applies.
2. My stations of the chosen language, the current one checked.
3. Language, Sound (mute and five levels), Schedule on or off.
4. Open RadioCruise · Settings · Quit.

Next and previous are not in the menu, because the list itself is. Every action works from the menu, because Linux
does not deliver icon clicks by default.

### 9.7 Languages of the interface

- Ukrainian, English, German, French, Spanish, Italian, Polish and European Portuguese (`uk`, `en`, `de`, `fr`,
  `es`, `it`, `pl`, `pt-PT`) (D-022). The system language is used if it is one of them, otherwise English; it can
  be changed in settings. This is separate from the languages the user listens to.
- One resource file per language, shared by the window and the tray menu, from the first change that shows any
  text. English is the reference. The build fails on a missing or unused key, different placeholders, or text
  written directly in the code.
- **The translations are not professionally reviewed.** They are produced by the agents that write the code, and
  nobody has checked the languages the owner does not read. The README says so and invites corrections. A
  missing text falls back to English.
- README in English with a Ukrainian version.

## 10. Platforms and packages

| Platform | Package | mpv | Notes |
|---|---|---|---|
| Ubuntu 24.04, 26.04 (x86_64) | `.deb`, built on 24.04 | package dependency | tray backend (AppIndicator or `linux-ksni`) chosen by test in `linux-tray-app` |
| macOS, Apple Silicon | `.app`, `.dmg`, ad-hoc signed | Homebrew | menu-bar only, template icon; built on GitHub runners, accepted on a real Mac (D-013) |
| Windows 11 x64 | NSIS | `mpv.exe`, path selectable | last |

If mpv is missing, the application opens and explains how to install it. It never downloads
executables.

**Identity.** Name RadioCruise, identifier `io.github.svdpack.radiocruise` (D-014). It fixes the
settings folder, so the login must be known before the first installable build. The check of the name is in
[release-preparation.md](../../research/release-preparation.md).

**macOS without an Apple account.** An application built on the same Mac should simply open. One downloaded
from GitHub must be allowed once per version in Privacy & Security. Steps are in
[stack-check.md](../../research/stack-check.md); the README explains them to other users. Notarisation is
possible only after the project has an Apple Developer account.

### Publication

- A public GitHub repository under MIT (D-001, D-015). The copyright line names "RadioCruise contributors". The owner creates it and pushes; agents never push.
- Standard GitHub runners, free for public repositories, build and test on Ubuntu and compile for macOS from
  the first push. Windows joins in its own change.
- The repository contains code and all project documents, with a fresh history and the separate project
  account `svdpack` as the commit author (D-023). Documents have been cleared of personal details. Before the first push an agent checks the whole
  history once more, using the list in [release-preparation.md](../../research/release-preparation.md).
- The README links to the generated playlist and states: no affiliation with the stations, no recording or
  relaying, and how a station can ask to be removed.

## 11. Non-functional requirements

| Area | Requirement |
|---|---|
| Reliability | recovery starts within 1 s of a reported drop and within 21 s of a stall |
| Start | sound within 12 s, or recovery begins |
| Endurance | 4 h without growth in processes, timers or files; CPU and memory of the shell and mpv recorded separately |
| Display | scrolling uses at most 3% of one processor core, and no display timer runs while the window is hidden; measured in `player-window` |
| Privacy | no telemetry; queries removed from logged addresses; no audio written to disk; titles never stored; the only servers contacted are those of the stations, their icons, Radio Browser and GitHub |
| Security | no TCP control port; WebView limited to local pages and typed commands; addresses validated; titles and icons from outside handled as in 9.2 and 6.5 |
| Accessibility | full keyboard use, visible focus, state in text as well as colour; display as text for screen readers; usable with 200% text |
| Testability | core and CI run without internet, against a local server that can close, stall, delay and return errors |

## 12. Risks

| Risk | Effect | Response |
|---|---|---|
| The cause of the CHAY stops is unknown | we fix the wrong thing | recovery covers every failure kind; the outage log records the real one; soak test over 100 minutes |
| Station addresses change | a station falls silent | several addresses per station; refresh by `stationuuid`; re-check command |
| Tray differs between Linux sessions | no visible control | early test of both backends; window and command line as alternatives |
| FFmpeg reconnection reuses an expired redirect | repeated failures | the next step reloads the stored address |
| No Mac in the development environment | macOS problems appear late | compile on macOS runners from the first push; sound and menu bar accepted on a real Mac |
| A station or music company objects to the list | the list shares the repository, so a complaint can reach the application too | rules of the legal note; prompt removal; list in its own directory, application works without it |
| Translations nobody can judge | wrong or odd texts | reference in English, automatic checks, corrections invited openly |
| Private data in the public history | cannot be fully undone | check before the first push; the owner decides on every finding |
| A hand-made list goes stale | dead stations | re-check command; reserve addresses; updates without a new application version |
| Titles come in any shape | strange text on the display, or a broken connection to mpv | bytes first, fixed cleaning rules, a collection of real samples in the tests |
| A station objects to its icon | removal request | clear one address in the list; letters appear; the station stays |
| Loading an icon tells a site that someone uses the application | small loss of privacy | only for the user's stations and visible rows, no cookies or referrer, stated in the README |
| A dangerous picture or address in someone else's playlist | attack on the computer or the home network | nothing is requested before the user adds the station; private addresses refused; every picture converted |
| A design approved as a prototype does not survive long texts | broken layout | German, Ukrainian and 200% text are checked in the first change with a window |

## 13. Acceptance criteria

The draft's test table (§8) applies except where section 2 changes it: a clean installation starts in manual
mode, and a station picked by hand outlives scheduled changes. In addition:

1. **Drop**: the test server closes the stream cleanly; sound returns without user action and the outage
   is logged.
2. **Stall**: the server stops sending but keeps the connection; reload starts within 21 s.
3. **Refused**: for 403 the next address is tried without repeating the first.
4. **Not audio**: an HTML page is never reported as playing.
5. **Offline**: with the network down no station is switched; playback resumes when it returns.
6. **Last resort**: the next one in My stations of the same language starts only after all addresses of the current
   station failed, at most 60 s after the sound stopped, with one notification. With switching turned off, no
   other station ever starts. "Return to …" works from the row and the tray menu, and nothing returns by itself.
7. **Stop** during any recovery step gives silence that lasts.
8. **CHAY soak**: at least 4 hours; every interruption is recovered and listed in the outage log.
9. **Languages**: Português (Portugal) contains only stations marked by a list or the user; a Brazilian
   station never appears there by itself. A third language can be added and used.
10. **Filters**: language, several countries and several styles combine, in the library and in the catalog; the count of stations without a style is visible.
11. **Services down**: with the catalog and GitHub unreachable, saved stations play; the interface
    shows cached results or a clear message.
12. **Ubuntu 26.04, GNOME, Wayland**: every action works from the tray menu alone.
13. **Station list**: every address is re-checked before publication, with date and result; the generated M3U8
    plays in mpv and VLC. The list contains no excluded station, and the application builds with an empty list.
14. **Schedule off**: with the schedule off, or after a station is picked by hand, no station changes because of
    the time of day.
15. **Lists**: M3U8, PLS, XSPF and JSON files are read as separate lists; damaged or HTML files give a clear
    message. A language and style added by the user survive an update of the built-in list, a new import of the
    same file, and a restart. An import or an update never changes My stations.
16. **Publication**: the pre-push report shows no unresolved finding.
17. **macOS**: the application starts on a real Mac both from a local build and from a downloaded one,
    following the written steps.
18. **Translations**: all eight languages have every key; the longest texts fit the window and the menu.
19. **Fixed player**: in all seven states, in the first two languages and in German, at normal and 200% text, the player
    block keeps its size and position when the state changes. No screen overflows at 440 px.
20. **Titles**: saved samples of every kind in 9.2 give the expected song, show or city; invalid bytes, broken XML and
    markup in a title change nothing but that line. With an address that sends no titles the display shows the city.
21. **Display**: every letter of the eight interface languages is drawn in all three styles; a Greek title is readable,
    an Arabic one is shown in the system font from right to left. With reduced motion nothing slides. A screen reader
    reads the state, station and song once per change. No timer of the display runs while the window is hidden.
22. **Flags**: every country in the catalog has a flag or the globe; every flag and style icon has a name. A language
    without a country shows its code.
23. **Station icons**: an unreachable, oversized, falsely named or script-carrying icon leaves the letters and harms
    nothing; an address leading into the local network is never requested. The repository contains no station logo.
24. **Two levels**: an imported playlist appears only in the library; its stations reach the player and the tray after
    "Add". Removing a station from My stations leaves it in the library.

## 14. References

- Decisions: [decisions.md](decisions.md) · Plan: [plan.md](plan.md) · Questions: [questions.md](questions.md)
- ADRs to be written in `project-foundation`: stack and mpv process; Radio Browser as the catalog, not
  onlineradiobox; recovery ladder; station list format and place;
  station icons as addresses; dot-matrix display with its own font.
- No PRD exists yet; `project-foundation` creates the documentation set.
