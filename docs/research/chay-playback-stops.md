# Why CHAY-FM stops in the web player

Tested on 2026-12-29 from Portugal. The reported symptom: playback on
[the onlineradiobox page](https://onlineradiobox.com/ca/chay/?cs=ca.chay) stops from time to time;
reloading or pause/play brings it back.

**Status: the stop was not reproduced in 14 minutes of direct listening or 126 minutes in the web player, so its cause is not proven.**
The most likely explanation is a dropped connection that the web player does not recover from. Our
player must handle every variant below, whichever one it is.

## Observed

| Check | Result |
|---|---|
| Page's stream address | `https://corus.leanstream.co/CHAYFM`, AAC LC, 57 kbps, progressive HTTP |
| Same station elsewhere | `https://live.leanstream.co/CHAYFM` (AAC 57 kbps), `https://live.leanstream.co/CHAYFM-MP3` (MP3 128 kbps, listed in Radio Browser) |
| Geo-restriction | none from Portugal: HTTP 200 and audio on all three |
| Expiring address | none: the plain address opens repeatedly with no token |
| Session cookie | the `corus` host sets `AISSessionId` with `Max-Age=6000` (100 minutes) |
| Continuous read, 17:37:40–17:51:39 UTC, both formats in parallel | one connection each for 840 s; no gap over 1.5 s, no disconnect; steady 57 and 128 kbps |
| Captured audio | 14 min 07 s each; no silence over 2 s, no decoding errors |

## Read in the page's player script

`radio.min.90816de8.js`, read as text and not run:

- on `error` it retries up to 5 times with growing delays, then stops and shows an error;
- on `ended` it does nothing for an ordinary station;
- it has no handler for `stalled` or `waiting`.

So if the server closes the connection cleanly, or data stops arriving without an error, nothing in this
script restarts playback.

## Web player at runtime

Watched in a browser on 2026-12-29, muted, with listeners on the media element. **No stop occurred in 126
minutes**, so what happens at a real stop is still not observed.

| Check | Result |
|---|---|
| Element source while playing | `https://corus.leanstream.co/CHAYFM`, played directly by the page's `<video>` (video.js) |
| Continuity | playback position advanced in step with the clock, no frozen sample |
| Events | no `waiting`, `stalled`, `error`, `pause` or `ended` |
| Audio buffered ahead | lowest sample 2.3 s |

A buffer this small means that even a short network pause can be heard. One connection outlived the 100-minute
cookie, which speaks against a fixed session limit of that length.

## Inferred, not proven

1. A clean close by a relay (restart, balancing, session limit) reaches the page as `ended`. It fits the
   symptom: silence, and a manual restart opens a new connection.
2. A network stall fits equally well.
3. A session limit tied to the 100-minute cookie is unlikely after the 126-minute run. Soak tests should still be
   longer than that.

## How mpv reports the same failures

mpv 0.41.0 (the Ubuntu 26.04 package), a local test server, `--ao=null`:

| Failure | What mpv reports | Consequence |
|---|---|---|
| Server closes cleanly | `end-file` with `reason: "eof"`, then `idle` | for live radio, **`eof` is a failure**, not a normal end |
| Connection open, no data | no `end-file` in 25 s; `paused-for-cache: true`, `core-idle: true`, `audio-pts` frozen | our own progress watchdog is required (mpv's network timeout defaults to 60 s) |
| HTTP 403 | `end-file`, `reason: "error"`, `file_error: "loading failed"` | the code appears only in log messages (`request_log_messages`) |
| HTML instead of audio | `file_error: "unrecognized file format"` | permanent error, do not retry |
| Clean close with FFmpeg `reconnect`, `reconnect_streamed`, `reconnect_at_eof` | reconnected 3 times in 20 s; `audio-pts` advanced without a break | short drops can be hidden entirely |

The reconnect result is for MP3 over plain HTTP on localhost. AAC, HLS, TLS and redirected addresses are
still to be tested. The [mpv manual](https://mpv.io/manual/stable/) also says `eof` can include broken
network connections.

## Consequences for us

1. Recover in layers: reconnect inside mpv, then reload the original address, then another address of the
   same station, and only then another station.
2. Reload from the stable address, never from the last redirect target.
3. Keep a local outage log (time, station, kind, how it recovered). It will answer the question this
   note could not.
4. Accept the player on CHAY with a run longer than 100 minutes; the research draft asks for 4 hours.
