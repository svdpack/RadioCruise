## Purpose

Defines the state and the errors that the application gives to its window, so that the window only draws and always agrees with the tray, and limits what the window may do.

## ADDED Requirements

### Requirement: Full state on request
The application SHALL give the window its full state in one answer: the user's wish, the playback state with its station,
the lost station while a substitute plays, the three display lines, volume, mute, mode, the languages with their My
stations, the active language and the interface language in use.

#### Scenario: Newly opened window
- **WHEN** the window opens and asks for the state
- **THEN** it receives everything above without further requests

#### Scenario: First state after the start
- **WHEN** the application has started and nothing was played
- **THEN** the wish is `stopped`, the playback state is `idle`, and the first display line says "Stopped" in the interface
  language

### Requirement: Wish and playback state are separate
The state SHALL report the user's wish (`playing` or `stopped`) separately from the playback state, which MUST be one of
`idle`, `connecting`, `playing`, `recovering`, `offline`, `exhausted`.

#### Scenario: Waiting for the network
- **WHEN** the user wants to listen and there is no network
- **THEN** the wish is `playing` and the playback state is `offline`

### Requirement: Ordered state changes
Every state SHALL carry a revision that grows with each change. The window MUST ignore a state whose revision is not newer
than the one it shows.

#### Scenario: Late message
- **WHEN** the window shows revision 13 and a state with revision 12 arrives
- **THEN** the window keeps showing revision 13

### Requirement: Uniform errors
Every failed request of the window SHALL return a code, a technical message and whether trying again makes sense. The codes
are `mpv_missing`, `offline`, `address_refused`, `not_audio`, `catalog_unavailable`, `list_unavailable`,
`icon_unavailable`, `invalid_playlist` and `invalid_config`. The interface MUST choose its text by the code.

#### Scenario: Error reaches the window
- **WHEN** a request fails because the settings are invalid
- **THEN** the window receives the code `invalid_config`, a message for diagnostics, and "do not try again"

### Requirement: Restricted window
The window SHALL load only pages that are part of the application and SHALL be able to call only commands that were allowed
explicitly.

#### Scenario: Remote content
- **WHEN** a page of the window tries to load a script or a picture from the internet
- **THEN** it is blocked

#### Scenario: Command without permission
- **WHEN** the window calls a command that is not in its list of permissions
- **THEN** the call is refused
