# Playlist format for the station list

Tested 2026-12-29 with mpv 0.41.0 and VLC 3.0.23 (Ubuntu packages), without sound output, playlists served from
a local server.

**Decision (D-019), following this note's recommendation: keep the list as one JSON file and generate an M3U8 playlist from it.** Our application
reads the JSON with all details; any other player opens the M3U8. For import, accept M3U/M3U8, PLS, XSPF
and our JSON.

The common formats play everywhere but have no standard place for
language, country or city. The only playlist standard that does, XSPF, does not open in mpv.

## What each format can hold

"Standard" means defined by the format; "convention" means players or IPTV tools agreed on it;
"own" means only our application would understand it.

| Field | M3U / M3U8 | PLS | XSPF | JSON (ours) |
|---|---|---|---|---|
| Name | convention, after `#EXTINF` | convention, `Title1` | standard, `title` | yes |
| Stable id | convention, `tvg-id` | no | standard, `identifier` (a URI) | yes |
| Language with region | convention, `tvg-language`; no agreed values | no | standard container, own meaning (`meta`) | yes |
| Country | convention, `tvg-country` | no | `meta` | yes |
| City, time zone | own attributes | no | `meta` | yes |
| Styles | convention, `group-title` | no | `meta` | yes |
| Several addresses per station | no; a second entry with the same id | no | standard, repeated `location` | yes |
| Codec and bitrate per address | own | no | `extension` with own XML | yes |
| Homepage | own | no | standard, `info` | yes |
| Address of the icon | convention, `tvg-logo` | no | standard, `image` | yes |
| Specification | none; [HLS](https://www.rfc-editor.org/rfc/rfc8216) standardises only its own use | none | [XSPF 1](https://www.xspf.org/spec) | our schema |

XSPF describes itself as "not a catalog format": it can carry our fields, but only our application would
understand them.

## What the players do

| File | mpv | VLC |
|---|---|---|
| M3U8 with extra attributes | plays, shows the name; attributes and unknown `#` lines ignored | the same |
| PLS | plays, ignores the names | plays, shows the names |
| XSPF | **fails**: "unrecognized file format" | plays; shows name, creator, annotation and link; ignores `meta` and `extension` |
| XSPF with two addresses | — | uses only the **last** `location`; when it is dead, does not try the other |
| JSON | fails | fails |

- Extra M3U8 attributes are therefore harmless, but not visible to the listener.
- Repeated addresses are of no use to other players in any format. The M3U8 should contain one entry per
  station with its best address.

## Alternatives considered

- **XSPF as the only file**: one standard file for everything, and VLC opens it. Against it: mpv does not,
  and XML is awkward to edit by hand.
- **M3U8 as the only file**: simplest, and what public radio lists such as
  [iprd](https://github.com/iprd-org/iprd) use. Against it: reserve addresses, codec, time zone and
  city would be our private inventions inside comments.

## Consequences for us

1. JSON with a published schema; the build checks it and generates the M3U8 with `tvg-id`, `tvg-language`,
   `tvg-country`, `group-title` and, where the list has an icon address, `tvg-logo` (D-026). The icon is an address
   on the station's own site, never a file of ours. Other players may load it by themselves.
2. In the application an M3U8 or PLS import leaves missing fields empty, and the user completes them locally.
   These additions survive a newer version of the file; without an id, stations are matched by address. Entries with the same `tvg-id` become reserve addresses.
3. mpv never receives a station playlist. The application parses it and passes single addresses. HLS
   (`.m3u8` as a stream) is told apart by its `#EXT-X-` lines.
4. XML import must not load external entities.
5. `tvg-logo` and XSPF `image` from an imported file are kept as addresses, but nothing is requested until the user
   adds the station to My stations. A foreign file must not make the application contact servers just by being opened.
