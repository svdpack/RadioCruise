# Name, identifier and first publication

Checked 2026-12-29.

## Name: RadioCruise

**No serious collision found.**

| Place | Result |
|---|---|
| GitHub | no repository of that name; the account name `radiocruise` is free |
| Snap Store, Homebrew, crates.io, npm | none |
| Flathub | no application of that name in the search results |
| App Store, Mac App Store (US search) | no RadioCruise; "CRUISE 102.1 FM" and "Cruize Radio" are apps of single stations |
| Google Play | the result page could not be read reliably |
| Domains | `radiocruise.com` has been registered since 1999 but does not resolve; `.app`, `.net`, `.org` and `.fm` show no registration |
| Trade marks | a search summary lists CRUISE RADIO in the US for travel information and entertainment |

The US mark is the only point to watch: the words are the same in reverse order, but the field is travel
media, not software. For a free tool the risk looks low (inference). The record
itself, EUIPO and the Portuguese register were not checked. Look again before any commercial use.

## Identifier

**`io.github.svdpack.radiocruise`**

- It claims only an account the owner controls. `com.radiocruise…` would claim someone else's domain, and
  `app.radiocruise…` one the owner does not have.
- [Flathub requires this form](https://docs.flathub.org/docs/for-app-authors/requirements) for applications
  hosted on GitHub, and it satisfies [Tauri's rules](https://v2.tauri.app/reference/config/).
- It fixes the settings folder and the macOS identity, so the login is needed before the first installable
  build. If the repository will belong to an organisation, use the organisation's name.

## Before the first push

Everything in the history becomes public, not just the latest files.

**Done before the build (D-023):** the documents were cleared of personal details, and the repository gets a fresh
history. Its commits carry the separate GitHub account made for the project, `svdpack`, not the owner's personal one.

**Rules from then on:**

- Commits use the name and e-mail of the project account, set only in this repository's git config. GitHub's option to
  [block pushes that expose a private e-mail](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/blocking-command-line-pushes-that-expose-your-personal-email-address)
  is worth turning on, but it checks only the most recent commit.
- Local tool and editor folders (`.claude/`, `.openidea/`) must be in `.gitignore`, not only in a local exclude file. The file
  does not exist yet; without it the first `git add` would include both folders.
- Documents describe test environments by platform and version, never by whose computer it was.

**The check still happens in `publish-preparation`**, because more commits will exist by then. An agent runs it and
reports before the owner pushes:

1. authors and committers of every commit are the project account; the first commit has a neutral
   `radiocruise.invalid` author, which is also fine;
2. every file in every commit, not only the current ones, is searched for keys, tokens, e-mail addresses, names,
   account names and home-folder paths, with a secret scanner and a text search;
3. no local tool folders, probe output, users' station lists or files with station logos are in the history;
4. no address of an excluded station appears in the list or the documents;
5. licence, README, removal contact and the "not affiliated" line are present; the licence names "RadioCruise
   contributors";
6. the report lists each finding and what was done. The owner decides and pushes.

The removal contact is an issue form in the repository, so no personal address is published.
