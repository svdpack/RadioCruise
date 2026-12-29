## Purpose

Defines what the saved settings of RadioCruise contain, which values apply when nothing was chosen, and what is refused, so that every part of the application reads them the same way.

## ADDED Requirements

### Requirement: Versioned settings document
The settings SHALL be one JSON document with a `schemaVersion`, and this version of the application SHALL use version 1.
A document with another or no version MUST be rejected without being changed.

#### Scenario: Version 1 is read
- **WHEN** a valid document with `schemaVersion` 1 is read and written again
- **THEN** all its settings keep their values and their order

#### Scenario: Newer version
- **WHEN** a document has `schemaVersion` 2
- **THEN** it is rejected with the code `invalid_config` and the reason names the version

#### Scenario: Not a settings document
- **WHEN** the text is damaged JSON or has no `schemaVersion`
- **THEN** it is rejected with the code `invalid_config`

### Requirement: Default settings
A missing setting SHALL take its default. The defaults MUST be: manual mode, volume 35, no playing on launch, no launch at
login, switching on failure on, checking for list updates on, interface language and theme from the system, display style
`brand`, and no path to mpv.

#### Scenario: Only the version is given
- **WHEN** the document contains only `schemaVersion` 1
- **THEN** every setting has its default value

#### Scenario: Unknown field
- **WHEN** a version 1 document contains a field the application does not know
- **THEN** the document is accepted and the known settings are read

### Requirement: Languages the user listens to
The settings SHALL hold an ordered list of languages, each with an ordered list of My stations. English and Português
(Portugal) SHALL be present by default, with English active.

#### Scenario: Default languages
- **WHEN** the default settings are created
- **THEN** they contain `en` and `pt-PT` in this order, and `en` is active

#### Scenario: Order is kept
- **WHEN** languages or My stations are saved in a certain order and read again
- **THEN** the order is the same

#### Scenario: One station in two languages
- **WHEN** the same station is in My stations of two languages
- **THEN** the settings are valid

### Requirement: Station references
My stations, schedule rules and the user's additions SHALL refer to a station by its list and its id within that list. The
stations themselves MUST NOT be stored in the settings document.

#### Scenario: Id with a separator
- **WHEN** an imported station has an id that contains `/`
- **THEN** the reference still leads to the same list and the same station

#### Scenario: Same id in two lists
- **WHEN** two lists each contain a station with the same id
- **THEN** their references differ

### Requirement: Invalid settings are refused with a reason
Settings SHALL be refused with the code `invalid_config` and the name of the wrong field when: the volume is outside 0–100;
a value is not one of the allowed ones; a language, list or rule id occurs twice; a station occurs twice in
My stations of one language; the active language is not in the list; a station reference is malformed.

#### Scenario: Volume out of range
- **WHEN** the volume is 101
- **THEN** the settings are refused and the reason names the volume

#### Scenario: Active language is missing
- **WHEN** the active language is not among the languages
- **THEN** the settings are refused and the reason names the active language

#### Scenario: Repeated station
- **WHEN** My stations of one language contain the same station twice
- **THEN** the settings are refused and the reason names that station

### Requirement: Fixed application identity
The application SHALL be named RadioCruise and SHALL use the identifier `io.github.svdpack.radiocruise` on every platform,
because the identifier decides where the settings are kept.

#### Scenario: Identity of a build
- **WHEN** the application is built
- **THEN** its name is `RadioCruise` and its identifier is `io.github.svdpack.radiocruise`
