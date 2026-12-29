# Streams of the prepared stations

Probed 2026-12-29, 17:39–17:42 UTC, from Portugal: HTTP request, `ffprobe`, then 6 seconds decoded with
a volume check. Machine-readable list: [station-sources.json](station-sources.json).

**Seven of the draft's eight stations play. 99.7 NOW answers HTTP 403.** The table shows the six that are in the
published list (D-020), and 99.7 NOW. FM104 also played, but its terms conflict with a public list, so its address is not
recorded here.

| Station | Plays | Best address found | Format | Address published by |
|---|---|---|---|---|
| Fresh 93.1 CHAY-FM | yes | `live.leanstream.co/CHAYFM-MP3` | MP3 128 | Radio Browser |
| Kiss FM Algarve | yes | `nl.digitalrm.pt:8024/stream` | MP3 128 | kissfm.pt player |
| Rádio Comercial | yes | `stream-icy.rayo.pt/comercial.aac`, HLS variant | AAC 128 | rayo.pt (Bauer) |
| Cidade FM | yes | `stream-icy.rayo.pt/cidade.aac`, HLS variant | AAC 128 | rayo.pt (Bauer) |
| RFM | yes | Triton redirector, `RFMAAC_SC` | AAC 64 | Radio Browser |
| 99.7 DJX | yes | `live.amperwave.net/direct/alphacorporate-wdjxfmaac-ibc2` | AAC 64 | Radio Browser |
| 99.7 NOW | **no** | Triton `KMVQFM` | — | not published; address guessed from the call sign |

Talk stations that also played:

| Language | Stations | Note |
|---|---|---|
| PT-PT | TSF, Renascença | Antena 1 played too; left out because RTP's terms limit links |
| English | RTÉ Radio 1, Newstalk (Ireland), WNYC (New York) | checked at 18:38 UTC; WNYC publishes its stream addresses itself |

KQED (San Francisco) and BBC World Service played too and are spare candidates. What the stations' terms
say about links: [station-list-legal.md](station-list-legal.md).

## Notes

- **99.7 NOW**: removed from the set (Q-011). Both mounts return 403. That fits a regional restriction but does
  not prove it; it was tried only from Portugal and the mount names are guesses.
- **CHAY**: the broadcaster's own player address returned 404, so the stream was not confirmed on the
  official site. The Radio Browser address avoids any dependency on onlineradiobox.
- **RFM and 99.7 DJX**: not confirmed on the stations' own sites.
- **Redirects**: Triton and AmperWave send each connection to a different server, AmperWave with a
  `session-id`; Bauer HLS adds session identifiers. Store only the stable address.
- **Track titles**: mpv received titles from CHAY (AAC) and Kiss.
- **Schedules**: the Fresh and Rádio Comercial show times in the draft's presets match
  [931freshradio.ca/shows](https://931freshradio.ca/shows/) and
  [radiocomercial.pt/programas](https://radiocomercial.pt/programas) today. The Kiss breakfast show has
  a "Mon–Fri 08–12" banner on kissfm.pt.
- A 6-second probe shows that a station plays now. It says nothing about long-term stability.
