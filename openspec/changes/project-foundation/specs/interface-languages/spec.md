## Purpose

Defines the languages of the RadioCruise interface, how one of them is chosen, and the rules that keep all translations complete and equal in the window and in the tray.

## ADDED Requirements

### Requirement: Eight interface languages
The interface SHALL be available in Ukrainian, English, German, French, Spanish, Italian, Polish and European Portuguese
(`uk`, `en`, `de`, `fr`, `es`, `it`, `pl`, `pt-PT`). English is the reference.

#### Scenario: Same text everywhere
- **WHEN** the tray side and the window ask for the same text with the same values in the same language
- **THEN** both get exactly the same characters, without invisible marks around the inserted values

#### Scenario: Plural forms
- **WHEN** a text with a number is shown in Ukrainian for 1, 2 and 5
- **THEN** each number can have its own word form

### Requirement: Choosing the interface language
With the setting "system", the interface SHALL use the first system language that is available, comparing the full tag
first and then the primary language. If none is available it SHALL use English. A language chosen in the settings
MUST win over the system language.

#### Scenario: Regional variant
- **WHEN** the system language is `de-AT`
- **THEN** the interface is in German

#### Scenario: Unsupported language
- **WHEN** the only system language is `ja-JP`
- **THEN** the interface is in English

#### Scenario: Explicit choice
- **WHEN** the system language is `de-DE` and the setting is `uk`
- **THEN** the interface is in Ukrainian

### Requirement: Missing text falls back to English
If a text is missing in the chosen language at run time, the interface SHALL show the English text and never a key or an empty
place.

#### Scenario: Text missing in Polish
- **WHEN** the interface is in Polish and one text exists only in English
- **THEN** that text is shown in English and the others in Polish

### Requirement: Complete translations are enforced
The project check SHALL fail, naming the language and the key, when a key is missing or extra in a language, when
placeholders differ from English, when a key is not used in the code, when the code uses a key that does not
exist, or when text for the user is written directly in the window's code.

#### Scenario: Missing key
- **WHEN** a key exists in English and not in Italian
- **THEN** the check fails and names `it` and the key

#### Scenario: Different placeholders
- **WHEN** the English text contains the seconds and the French one does not
- **THEN** the check fails and names `fr` and the key

#### Scenario: Unused key
- **WHEN** a key exists in all languages and no code uses it
- **THEN** the check fails and names the key

#### Scenario: Text in the code
- **WHEN** a page of the window contains a visible word that is not the product name
- **THEN** the check fails and names the file and the line
