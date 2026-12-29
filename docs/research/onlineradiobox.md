# onlineradiobox.com as a station source

Checked 2026-12-29. Read by hand: `robots.txt`, the terms page, one station page
([CHAY-FM](https://onlineradiobox.com/ca/chay/)) and the player script that page loads. No crawling.

**Verdict: technically it has everything we want; we should not take data or streams from it.**
Keep it as an external link and as a hint for finding a station by name elsewhere. This confirms §5 of
the [research draft](radio-tray-spec.md).

## What a station page exposes

| Data | Present | Where |
|---|---|---|
| Stream URL | yes | `stream` and `streamType` attributes of the play button |
| Broadcast language | yes | link to `/search?l=<code>` |
| Country, region, city | yes | breadcrumb (`/ca/`, `/ca/Ontario-/`) |
| Genres | yes | links such as `/ca/genre/top40/` |

There is no documented public API. One page was read, so completeness across the site is not measured.

## What is permitted

- [`robots.txt`](https://onlineradiobox.com/robots.txt) (last modified 2025-10-12), for `*`: disallows
  `/ping*`, `/*/*/player/*` and `/json/*`. Station pages are not disallowed for generic agents.
- [Terms](https://onlineradiobox.com/terms?lang=en) (updated 10/09/2026, as the page writes it):
  - §4 prohibits copying, reproducing, republishing or distributing site content "in any manner";
  - §4.1 allows streaming "solely by means of the audio player embedded in or facilitated by the
    Service", under a personal, non-commercial, revocable licence.

`robots.txt` permitting a page does not override the terms. This is a plain reading, not legal advice.

## Consequences for us

1. No scraping, no copied database, logos or stream URLs, no embedded web player.
2. An onlineradiobox link pasted by the user is matched locally (country and slug) with the `reference`
   field of a known station; for an unknown one the app offers a catalog search by name.
3. Every need the site would cover (language, country, genre, stream) is covered by
   [Radio Browser](station-catalog.md), whose data is public domain, and by the broadcasters' own sites.
