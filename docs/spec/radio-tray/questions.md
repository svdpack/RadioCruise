# Questions — radio-tray

Format: `.claude/skills/feat/references/state-format.md`.
To answer manually: fill `answer`, set `status: answered` and `answered_by: user`.

## Q-001: Who is the application for?
- scope: spec
- status: answered
- context: decides cost, packaging and legal work. Public distribution needs a check of permission for every included stream and logo, a licence for our code, mpv licence duties if it is bundled, and a paid Apple account (USD 99 per year) for a normal macOS install.
- options: A) personal use only  B) personal use now, but keep a public release possible  C) public from version 1
- proposal: B — personal packages with mpv installed by apt or Homebrew; no logos or bundled mpv, so nothing blocks a later release
- answer: (translated) The owner wants to publish the application repository publicly. The station list is published separately from that repository (clarified later by the owner; it replaces the earlier idea of a separate file inside it), and the README mentions that the playlist exists. The project has no Apple Developer account for now; macOS users build or allow the application themselves.
- answered_by: user
- applied: yes

## Q-002: When may the application change to another station by itself?
- scope: spec
- status: answered
- context: the BRD allows it as a last resort. The research draft allows it only in schedule (Auto) mode and, for a station chosen by hand, only offers a retry. The owner chooses CHAY by hand, so under the draft it would fall silent.
- options: A) always, once all addresses of the station failed  B) only in Auto mode, as in the draft  C) always, with a switch in settings to turn it off
- proposal: C, on by default — it follows the BRD and keeps control with the user
- answer: C (translated, paraphrased): if a station is lost and its stream cannot be restored, switch to the next one; this can be turned off in settings. The schedule is an additional feature: when the user simply wants to listen to a station, the application does not interfere.
- answered_by: user
- applied: yes

## Q-003: How long may it be silent before another station starts?
- scope: spec
- status: answered
- context: short drops usually recover on the same station within seconds. A shorter limit means less silence but more unwanted changes. The limit counts from the moment the sound stops and covers retries and all other addresses of the same station.
- options: A) about 30 s  B) about 60 s  C) about 2 minutes
- proposal: B — time for the retries (at once, then 2, 5, 15 s) and one other address
- answer: B — about 60 s
- answered_by: user
- applied: yes

## Q-004: What happens when nothing plays at all?
- scope: spec
- status: answered
- context: the draft waits for a manual action, a network change or a new schedule slot. The radio would then stay silent after a long station outage.
- options: A) keep trying slowly, every 60 s, until Stop  B) wait for a manual action, as in the draft  C) try for 30 minutes, then wait
- proposal: A — closest to "play reliably"; the menu shows that it is retrying
- answer: A — keep trying every 60 s until Stop
- answered_by: user
- applied: yes

## Q-005: Should it return to the original station after a substitute?
- scope: spec
- status: answered
- context: returning cuts the substitute mid-programme; not returning leaves the owner on a station they did not choose. Checking uses one short silent connection.
- options: A) return automatically once the original has played steadily for 30 s in a silent check, checked every 5 minutes  B) show "Return to …" in the menu only  C) stay on the substitute
- proposal: A
- answer: B — only a menu item "Return to …"
- answered_by: user
- applied: yes

## Q-006: How should it report a change to a substitute station?
- scope: spec
- status: answered
- context: the change is audible, but the reason may not be clear.
- options: A) menu and icon only  B) one system notification per change, plus menu and icon  C) also notify about every short recovery
- proposal: B — short recoveries go only to the log
- answer: B — one system notification per change, plus menu and icon
- answered_by: user
- applied: yes

## Q-007: Which stations count as European Portuguese?
- scope: spec
- status: answered
- context: the catalog calls Brazilian and European stations alike "portuguese"; only 20% of them are in Portugal. Of 552 working stations in Portugal, 97 have no language at all, including entries for Antena 1 and Observador.
- options: A) all of Portugal with language Portuguese or empty, marking the empty ones "unconfirmed"  B) only Portugal with language Portuguese (hides those 97)  C) only stations confirmed by hand
- proposal: A — nothing important disappears, doubtful ones are visible, and any station can be corrected locally. Brazil and other countries become separate groups
- answer: C (translated): "we will compile the list by hand"
- answered_by: user
- applied: yes

## Q-008: Which languages can be used in version 1?
- scope: spec
- status: answered
- context: the draft has two fixed profiles, English and Português (Portugal). The catalog has hundreds of language values. Adding a language needs no extra data, only a way to create a profile.
- options: A) only the two profiles  B) the two profiles, plus adding any catalog language as a new profile
- proposal: B — small extra work, and useful when a new language is started
- answer: B — the two profiles, plus adding any catalog language as a new profile
- answered_by: user
- applied: yes

## Q-009: Is the weekly schedule in version 1, and when?
- scope: spec
- status: answered
- context: the draft describes in detail switching by show times; the BRD does not mention it. It takes two of the 15 planned changes.
- options: A) yes, on Linux, after reliable playback and the catalog, before macOS  B) yes, but after macOS  C) leave it out
- proposal: A — it is shared code, so macOS gets it for free
- answer: A — in version 1, on Linux, before macOS
- answered_by: user
- applied: yes

## Q-010: Does the first launch start with the schedule on?
- scope: spec
- status: answered
- context: the presets have `mode: auto`, so a working schedule would change stations by time of day. Someone who does not know about it could take that for the very fault the application should fix. Before the schedule exists, the mode is always manual.
- options: A) manual; the schedule is offered at first launch  B) schedule on, as in the presets
- proposal: A — the prepared rules stay ready to turn on
- answer: A — manual at first launch. Follows from the owner's answer to Q-002: the schedule is an additional feature and must not interfere with someone who just listens to a station.
- answered_by: user
- applied: yes

## Q-011: What to do with 99.7 NOW (KMVQ)?
- scope: spec
- status: answered
- context: it answers HTTP 403 from Portugal and is not in the catalog. This fits a regional restriction, but that is not proven. The other seven prepared stations play.
- options: A) leave it out of the prepared set  B) keep it, marked "needs a source"  C) replace it with another US pop station that plays from Portugal
- proposal: A — it was only an extra; the catalog offers many replacements
- answer: A — leave it out of the prepared set
- answered_by: user
- applied: yes

## Q-012: Should the prepared set include talk stations?
- scope: spec
- status: answered
- context: the prepared stations are mostly music, with little speech between songs. For immersion, news and talk give far more language. Antena 1, TSF and Renascença played in our check; English talk stations have not been checked yet; the catalog lists 1,162 with news or talk tags in the main English-speaking countries.
- options: A) no, keep the draft's set  B) add three Portuguese and two or three English talk stations to "Prepared", not to favourites  C) add them to favourites as well
- proposal: B — available in one click without changing the favourites chosen in the draft
- answer: B — add three Portuguese and two or three English talk stations to the list, not to favourites
- answered_by: user
- applied: yes

## Q-013: How will the macOS version be built and tested?
- scope: spec
- status: answered
- context: a macOS package cannot be built on Linux. Sound and the menu bar must be checked on a real Mac in any case. The project also has no remote repository yet.
- options: A) the owner builds on a Mac from instructions  B) GitHub repository with macOS runners for builds, and a real Mac for acceptance  C) develop directly on a Mac at that stage
- proposal: B, in a private repository — every change is compiled for macOS from early on; the owner only installs and listens. Runner minutes may cost money beyond the free allowance
- answer: B — GitHub repository with macOS runners for builds, and a real Mac for acceptance. The repository is public (Q-001). The owner creates it and pushes.
- answered_by: user
- applied: yes

## Q-014: What are the application's name and permanent identifier?
- scope: spec
- status: answered
- context: "Radio Tray" is a working name, and an existing Linux player is called Radiotray-NG. The identifier fixes the settings folder and the macOS identity, so changing it later means moving user data.
- options: A) keep "Radio Tray" with identifier `app.radiotray.desktop`  B) another name and identifier, given by the owner
- proposal: A for personal use; choose a distinct name before any public release
- answer: B — the name is RadioCruise
- answered_by: user
- applied: yes

## Q-015: Does Radio Browser search stay in version 1, next to our list?
- scope: spec
- status: answered
- context: our list is precise but small (about 13 stations at the start). The BRD asks for filters by language, country and style, which need many stations. Radio Browser is an open catalog with about 19,000 English entries and 552 stations in Portugal. It cannot tell European from Brazilian Portuguese; our list does that (Q-007). Legally, our list contains only stations we chose, while search shows whatever the catalog holds, which is closer to the TuneIn case; other open players do the same, and we found no complaint against them.
- owner input so far (translated): "we publish the list separately". Search was not answered.
- options: A) yes, as a separate "More stations" search  B) not in version 1; filters work only on our list  C) never
- proposal: A — without it, filters have almost nothing to filter
- answer: A — yes, in version 1, as a separate "More stations" search
- answered_by: user
- applied: yes

## Q-016: Under which licence is the repository published?
- scope: spec
- status: answered
- context: raised by the answer to Q-001. Without a licence nobody else may legally use the code. mpv stays a separate program installed by the user, so its licence does not decide ours.
- options: A) MIT  B) GPL-3.0  C) no licence for now
- proposal: A — shortest and most common for a small tool
- answer: A — MIT
- answered_by: user
- applied: yes

## Q-017: Where is the station list published?
- scope: spec
- status: answered
- context: the research (docs/research/station-list-legal.md, not legal advice) finds a low risk for links to official open streams, with the same legal nature in every place. The place decides how much a complaint can affect: GitHub acts on a whole repository when all of it is disputed.
- owner input so far (translated): the list is published separately from the repository; but if this does not violate the stations' rights, it may also live in the repository and be updated there from time to time.
- options: A) in the application's repository  B) in its own public repository, linked from the README  C) not published; it stays the owner's personal file
- proposal: B — a complaint cannot affect the application, and the list is updated without releases. C is the only option with no publication risk at all
- answer: A — in the application's repository
- answered_by: user
- applied: yes

## Q-018: How does a new installation get its first stations?
- scope: spec
- status: answered
- context: split from Q-017. A player with a built-in list is treated in EU case law by what the list contains; with official streams only, both ways are acceptable. Without the built-in list the code holds no stations at all.
- options: A) the first launch offers "Load the RadioCruise station list": one click, then kept locally  B) the list is built into the application  C) the application starts empty, and the user imports a file
- proposal: A — nearly as quick as B, and the application and the list stay independent
- answer: B — the list is built into the application
- answered_by: user
- applied: yes

## Q-019: How is the list updated afterwards?
- scope: spec
- status: answered
- context: split from Q-017. Stream addresses change, and the list should be corrected without a new application version. A check is one request to GitHub, which sees the computer's IP address.
- options: A) a check once a week; changes are shown and applied after confirmation; can be turned off  B) only by a menu action  C) automatic, without asking
- proposal: A — dead addresses get repaired, and nothing changes unnoticed. The user's own changes are never overwritten
- answer: A — a check once a week, changes shown and applied after confirmation, can be turned off
- answered_by: user
- applied: yes

## Q-020: In which format is the list published?
- scope: spec
- status: answered
- context: tested in docs/research/playlist-format.md. M3U8 opens in mpv, VLC and most players, but has no standard place for language, city or reserve addresses. XSPF has room for everything and opens in VLC, but not in mpv. No player opens JSON.
- owner input so far (translated): "I think we should support some standard playlist format, but I am not sure it allows metadata".
- options: A) JSON with all details for our application, and an M3U8 generated from it for any other player  B) one XSPF file for everything  C) one M3U8 file, with our details as extra attributes
- proposal: A — all details are kept, and there is still an ordinary playlist for everyone. Import accepts M3U, M3U8, PLS, XSPF and our JSON in every case
- answer: A — JSON plus a generated M3U8. In addition (translated): support different lists, and where a list lacks data, the user can add it locally.
- answered_by: user
- applied: yes

## Q-021: Which stations go into the published list?
- scope: spec
- status: answered
- context: two kinds need a decision. (1) The terms of RTP (Antena 1) allow links only to its home page without written consent, and the terms of FM104 forbid including any part of its service in a collection. (2) Canadian and US stations (CHAY, 99.7 DJX, WNYC) may be licensed only for their own country; an English court held a large commercial directory liable for such links. Any station can still be added by the owner personally.
- options: A) all official open streams, removed on request  B) as A, but without Antena 1 and FM104 until they agree in writing  C) as B, and also without the Canadian and US stations; the owner keeps those in a personal list
- proposal: B — respects express wishes and keeps CHAY. C is the most cautious, but the public list would shrink from 11 stations to 8, all in Portugal and Ireland
- answer: (translated) "We can have several lists: put the ones that are allowed to be published in our repository, and add those that are not separately somehow." Interpretation, reported to the owner: the published list follows option B (without Antena 1 and FM104, with CHAY, 99.7 DJX and WNYC); the rest can live in the owner's local lists. The owner confirms the final contents before publication.
- answered_by: user
- applied: yes

## Q-022: What exactly becomes public with the first push?
- scope: spec
- status: answered
- context: a push publishes the whole history, including commit authors, and docs/ contains the planning and the legal research. GitHub offers a noreply address for commits. Agents do not rewrite history; the owner would create a new one or approve a fresh start.
- options: A) this repository as it is  B) a fresh history with the GitHub noreply address, with code and all documents, after personal details are removed from the documents  C) a fresh history with the noreply address, with code and user documentation only; planning and research stay private
- proposal: B — one repository, simple to work with, and the e-mail address stays private. C also hides the legal research, but needs a second, private place for the planning documents
- answer: B (translated): "then recreate the current git and clean out the personal data". One repository with a fresh history, the GitHub noreply address, and all documents after personal details are removed.
- answered_by: user
- applied: yes

## Q-023: Which languages do the interface and README have?
- scope: spec
- status: answered
- context: the draft asks for a Ukrainian interface first, with texts in a resource file. It was written for personal use; the repository is now public.
- options: A) Ukrainian only, as in the draft  B) Ukrainian and English interface; README in English with a Ukrainian version  C) Ukrainian interface, README in English
- proposal: B — the texts are few, and visitors from other countries can use the application
- answer: (translated) "In addition to Ukrainian and English, add the main EU languages." Interpretation, reported to the owner: the interface in uk, en, de, fr, es, it, pl and pt-PT; the README in English with a Ukrainian version.
- answered_by: user
- applied: yes

## Q-024: Which station starts when the current one is lost?
- scope: spec
- status: answered
- context: raised by the design (F-01). There is no longer a separate set of favourites, and the owner does not want one for automatic switching.
- options: A) the next one in My stations of the same language, in list order, after 60 s; can be turned off  B) no automatic switching at all, only repeated attempts
- proposal: A
- answer: A — the next one in My stations of the same language, in list order; can be turned off
- answered_by: user
- applied: yes

## Q-025: Where do the stations' official icons come from?
- scope: spec
- status: answered
- context: raised by the design (F-08). The legal note advises against shipping logos.
- options: A) the application takes the icon from the station's own site on the user's computer; letters if there is none; the user can choose a file  B) letters only, or the user's own file  C) logos in the repository
- proposal: A
- answer: (translated) "Can we use, in the playlist, links to the icon on the official site? Is that not forbidden?" The owner's idea replaces A: the station list holds the address of the icon on the station's official site, provided the legal note finds this acceptable. No logo files in the repository. Letters on a colour are shown when there is no icon; the user can choose a file.
- answered_by: user
- applied: yes
