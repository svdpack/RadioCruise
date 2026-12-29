## Purpose

Defines the one command that verifies the whole project for developers, agents and CI, and what its success guarantees.

## ADDED Requirements

### Requirement: One entry point
`make check` SHALL run every check of the project: formatting, lint, types, tests, generated contracts, translations,
documents and the build of the application. It MUST return a non-zero exit code if any of them fails.

#### Scenario: Clean project
- **WHEN** all tools are installed and `make check` runs on an unchanged copy
- **THEN** it succeeds and leaves no changed files

#### Scenario: Failing part
- **WHEN** one test fails
- **THEN** `make check` fails

### Requirement: Nothing is skipped silently
If a needed tool or system package is missing, the check SHALL fail and name it. The parts that do not need the system
libraries of the window SHALL be available as a separate command, `make check-core`.

#### Scenario: Window libraries are missing
- **WHEN** the WebKitGTK development package is not installed
- **THEN** `make check-core` can succeed, and `make check` fails and names the package

#### Scenario: Overview of the tools
- **WHEN** `make doctor` runs
- **THEN** it lists every needed tool and package as found or missing, and what each is for

### Requirement: Checks without radio stations
Tests SHALL NOT contact stations, catalogs or any other server. The internet is needed only to download pinned
dependencies.

#### Scenario: No network
- **WHEN** dependencies are already downloaded and the network is off
- **THEN** the checks give the same result

### Requirement: Generated contracts stay current
The types the window uses SHALL be generated from the application's own types, and the check SHALL fail when the two differ.

#### Scenario: Contract changed in one place
- **WHEN** a field of the state is renamed and the types are not generated again
- **THEN** the check fails and names the command that generates them

### Requirement: Documents are checked
The check SHALL fail when a relative link or heading link in the project's documents leads nowhere, when one of the seven Memory
Bank files is missing, or when a Memory Bank, product or technical document is longer than 200 lines.

#### Scenario: Broken link
- **WHEN** a document links to a file that does not exist
- **THEN** the check fails and names the document and the link

### Requirement: Local files stay out of the repository
Tool and editor folders, build output, logs, environment files and the user's own station lists SHALL be ignored by git, while
lock files SHALL be tracked.

#### Scenario: Adding everything
- **WHEN** all files are added to git after a full build
- **THEN** no ignored kind of file is included and both lock files are
