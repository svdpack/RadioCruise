# Design brief — RadioCruise

**The design is approved** (D-024, 2026-12-29). What to build from:

| What | Where |
|---|---|
| Look, layout and wording | prototype 3: [mockups.md](mockups.md), source [prototype.html](prototype.html) |
| Decisions F-01 to F-17 | [feedback.md](feedback.md) |
| Icons | [icons/](icons/): controls, styles, tray states. The 12 flags there are samples; the build uses the full set named in spec 9.4 |
| Colours and application icon | [research-design](../../research/research-design/README.md), used unchanged |
| Behaviour, states, data | [specification](../../spec/radio-tray/spec.md), sections 5, 6 and 9 |

If the prototype and the specification differ in behaviour, the specification counts. Its data (stations, songs,
languages) are samples.

## Existing design artifacts

Working prototype 3 at the address in [mockups.md](mockups.md). The first canvas is superseded and must not be used.
Later changes to the design continue from the prototype; a new round is recorded in `feedback.md` and needs the
owner's approval again.

## Constraints that still hold

- The player opens at 440 × 580 px and can be resized; its upper block keeps one size and position in every state.
- **Not checked in the prototype: German text and 200% text.** `ui-components` and `player-window` check both. At
  200% the player block may be larger, but it still must not change between states.
- Full keyboard use, visible focus; the order of My stations can be changed without a mouse. State always in words as
  well as colour. Reduced motion respected.
- A flag or style icon always has a name: beside it, or as a tooltip and accessible name.
- System font everywhere except in the display. Plain HTML and CSS, no UI framework.
- Eight interface languages; names of stations and shows stay in their own language.
- No logo files of stations in the repository, no advertising.
- If the system has no tray, the window is the whole player.

## What the prototype does not show

To be built from the same components, without a new design round:

- in the station editor: homepage, and which values are the user's own, with a way back to the list's value;
- in the library: which list a station comes from; renaming, switching off and removing lists;
- in My stations: dragging and a "lower" button beside "higher";
- in Settings: the path to mpv;
- more than seven language tabs, more than ten stations, and tabs of languages without a flag.
