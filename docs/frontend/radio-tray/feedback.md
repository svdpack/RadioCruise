# Design feedback — RadioCruise

## Round 1, 2026-12-29 (owner, translated and condensed)

Applies to prototype 2. The spec and the brief are updated after the design is approved.

| # | Decision | Effect |
|---|---|---|
| F-01 | Two levels only: the **library** (everything that can be added) and **My stations** of each language (what the user listens to, about 10 at most). The library is shown only while looking for a station | the separate "favourites" flag and star disappear; "favourites" in the spec become "My stations" |
| F-02 | The main screen is a minimal player: no search, filters, adding or tabs | everything else moves to one menu |
| F-03 | The accent is on the current station; the list below is quiet and only switches stations | tiles (option B) are dropped, a plain list stays |
| F-04 | The top block never changes its size or position | every state is shown inside the same display; "Return to" does not move anything (see F-15) |
| F-05 | The current song is shown when the stream sends it, scrolling, on a display like a car stereo with large pixels, together with the time | dot-matrix display; see the check below |
| F-06 | Flags instead of country names, and flags for switching the language | adding a language is in the menu |
| F-07 | Icons for the main styles | 19 style icons |
| F-08 | A station icon, preferably the official one | see "Station icons" below |
| F-09 | Vertical volume control | |
| F-10 | One icon set made in advance | [icons/](icons/): 33 controls, 19 styles, 12 flags, 4 tray states |
| F-11 | The owner's palette and application icon | [research-design](../../research/research-design/README.md); its tokens are used unchanged |

### Read by the designer, to be confirmed by the owner

- **Automatic switching.** The owner does not want a separate set of stations for it. Reading: the substitute is
  simply the next one in My stations of the same language; it can still be turned off (D-002).
- **Station icons.** Logos are not shipped in the repository (legal note). Proposal: the application takes the icon from
  the station's own site on the user's computer and keeps it locally; the user can choose a file; otherwise letters on a
  colour are shown. The prototype shows only the letters.
- **English is marked with the British flag.** It stands for the language, not for the country of a station.

## Round 2, 2026-12-29 (owner, translated and condensed)

The owner likes prototype 2 very much. Changes made in prototype 3:

| # | Decision | Effect |
|---|---|---|
| F-12 | The player follows the theme | light player in the light theme; the display keeps its own colours |
| F-13 | All three display styles stay | a choice with samples in Settings: brand (default), amber, LCD |
| F-14 | Volume stands beside the display and has its height | |
| F-15 | The row with the current station's icon, city and styles is removed; the list already shows them | "Return to" moves into the lost station's own row in the list, so nothing shifts |
| F-16 | Under the display: controls on the left, languages on the right as tabs joined to the list | the chosen tab has the colour of the list; seven languages fit at 440 px |
| F-17 | A lower player | 238 px instead of 310 px, the same in every state |

### Track titles: one short check on 2026-12-29

| Station | What the stream sent |
|---|---|
| CHAY | artist and title, with extra characters around them (`. - … ~`) |
| Kiss | artist and title |
| Rádio Comercial, Cidade FM (Icecast address) | XML with artist, title, show and presenter; the HLS addresses sent nothing |
| TSF | name of the programme, not in UTF-8 |
| RFM, 99.7 DJX, Renascença, RTÉ Radio 1 | nothing |
| Newstalk, WNYC | an empty title |

So titles need cleaning, XML parsing and character set detection. Without a title the display shows the city.
