# Station catalog: Radio Browser

Measured 2026-12-29, 17:36–17:51 UTC, from Portugal, against `de1.api.radio-browser.info`
(server 0.8.28; 70,761 stations, 924 marked broken).

**Verdict: use it as the catalog.** Language and country are good enough to be the main browsing keys.
European Portuguese must be derived from the country, because the language field does not separate it.

## Rules of use

- [Overview](https://api.radio-browser.info/): free, no key; usable in free and non-free software; the
  collected data (names, tags, stream and homepage links, language, country, state) is public domain.
  That covers the data, not the broadcasts or logos.
- [How to](https://api.radio-browser.info/howto): discover servers by DNS (`all.api.radio-browser.info`,
  or SRV `_api._tcp.radio-browser.info`), randomise, move to the next on failure; send a descriptive
  User-Agent; identify stations by `stationuuid`; filter by `countrycode`; send `/json/url` on user clicks.
- Two servers answered SRV today: `de1` and `fi1`. Responses are cached for up to 10 minutes.

## How many stations

"Working" is the catalog's own last check (`lastcheckok=1`).

| Query | Entries | Working | HTTPS | HLS |
|---|---|---|---|---|
| language exactly `english` | 19,195 | 18,966 | 14,434 | 1,176 |
| of those, in US/GB/CA/IE/AU/NZ | — | 14,113 | — | — |
| language contains `portuguese` | 2,571 | 2,536 | 2,234 | 117 |
| country PT, any language | 557 | 552 | 408 | 32 |
| country BR, any language | 2,895 | 2,853 | 2,590 | 263 |

English by country: US 9,566 · GB 1,645 · AU 1,467 · CA 1,120 · IE 159 · NZ 156. Another ~4,850 are
elsewhere (DE 562, AE 506, …), which is why the country filter matters for English too.

### Does "working" mean it plays?

Random samples of 40, decoding 4 seconds of audio with ffmpeg:

| Group | Played | Notes |
|---|---|---|
| Country PT, language contains "portug" | 39/40 | 1 silent during the probe |
| Country PT, language empty | 40/40 | |
| English, six core countries | 38/40 | 1 silent, 1 DNS error during the test |
| English, any country | 37/40 | HTTP 404, HTTP 451, one immediate end of stream |

The samples are small, so read them as "most play", not as exact rates. A first PT run reported many
input/output errors; they coincided with local DNS failures and disappeared in a slower rerun
with retries, so that run is discarded. The lesson is kept: a local network failure looks like a dead
station unless it is told apart.

## Telling European from Brazilian Portuguese

| Signal | Result |
|---|---|
| Language exactly `portuguese` | 2,057 working stations: BR 1,541, **PT 411 (20%)**, AO 60, no country 12, CV 9, MZ 9, other |
| Explicit European label (`português (portugal)`, `pt-pt`) | 5 stations in total |
| Explicit Brazilian label | only 644 of 2,853 stations in BR (23%) |
| `languagecodes` | only `pt`; no regional variant |
| `countrycode=PT` | 552 working; 439 Portuguese without a Brazilian label, 97 with no language, 5 with a Brazilian label |

- **The language field alone cannot do it**: four of five "portuguese" stations are not from Portugal.
- **Country PT is the usable signal.** Of its 5 Brazilian-labelled entries, at least two have `.br`
  homepages; another is TSF, a national Portuguese news station that is simply mislabelled. The label
  must not exclude a station by itself.
- **The 97 with an empty language include major stations** (Antena 1–3 entries, Observador, Cidade FM).
  A strict `language=portuguese` filter hides them; they also include a few that are not in Portuguese.
- Country is where the station is based, not proof of the hosts' accent. Nobody listened to these
  stations, so the accuracy of the rule on air is **not verified**.

Decision (Q-007): the owner compiles the European Portuguese list by hand, so none of these signals defines
it. They stay useful for finding candidates: country PT, including entries with an empty language.

## Genres

Tags are free text: 5,317 distinct values in the English and PT sets. 225 of 552 PT stations (41%) and
5,797 of 18,966 English ones (31%) have none. A style filter therefore needs a curated map from tags to
about 15 groups, and must show how many stations have no style. News/talk tags: 56 PT stations and
1,162 in core-English countries, useful because speech is what language immersion needs.

## Consequences for us

1. The full English list is a 23 MB response, so page on the server (`limit`/`offset`, sorted by
   `clickcount`). All of PT is about 0.65 MB.
2. A few entries are duplicates or numbered edge servers (`22593.live.streamtheworld.com`); prefer the
   redirector address of the same station when there is one.
3. Two of the eight prepared stations, Kiss FM Algarve and 99.7 NOW, were not found; see
   [station-sources.md](station-sources.md). Manual addresses stay necessary.
4. Saved stations never depend on the catalog being reachable.

## Alternatives

No other free catalog was measured, since Radio Browser covers every need. onlineradiobox.com is
excluded for [its terms](onlineradiobox.md). Comparable apps: [Shortwave](https://apps.gnome.org/Shortwave/)
(GNOME, uses Radio Browser, plays in the background) and
[Radiotray-NG](https://github.com/ebruck/radiotray-ng) (Linux tray player, GPL-3.0; the latest release
with packages, 0.2.10 of 2025-10-18, lists Ubuntu up to 25.10). Neither was installed or tested.
