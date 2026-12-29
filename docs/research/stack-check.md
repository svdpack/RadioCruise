# Stack check: Rust, Tauri 2, mpv

2026-12-29. Verifies the stack proposed in §2 of the [research draft](radio-tray-spec.md).

**Verdict: the proposal holds; no reason to change it.** Three points need care: Linux tray clicks, how
mpv reaches the user's Mac, and mpv's licence if we ever bundle it.

## Versions

| Part | Current | Note |
|---|---|---|
| tauri | 2.13.1 (2026-12-13) | depends on tray-icon ^0.27 |
| plugin single-instance / autostart | 2.5.5 / 2.7.0 | |
| jiff · hickory-resolver | 1.1.1 · 0.26.4 | |
| mpv in Ubuntu | 26.04: 0.41.0 · 24.04: 0.37.0 | both have JSON IPC; 0.37 not tested by us |
| mpv in Homebrew | 0.42.0, bottles for arm64 macOS | |
| Packages needed to build on Ubuntu | `libwebkit2gtk-4.1-dev`, `libayatana-appindicator3-dev` | from Tauri's prerequisites |

## Tray on Ubuntu, GNOME and Wayland

- Tested on Ubuntu 26.04 (GNOME Shell 50.1, Wayland) with the `ubuntu-appindicators` extension enabled:
  D-Bus reports `IsStatusNotifierHostRegistered = true`. So a tray host exists. No Tauri tray was
  built, so the icon itself is **not verified**.
- Default backend: click events are not delivered on Linux, tooltips are unsupported, the icon may stay
  invisible without a menu, and a menu once set can be changed but not replaced
  ([TrayIconBuilder](https://docs.rs/tauri/latest/tauri/tray/struct.TrayIconBuilder.html),
  [TrayIconEvent](https://docs.rs/tauri/latest/tauri/tray/enum.TrayIconEvent.html)). Every action must
  therefore be in the menu, as the research draft already requires.
- New since that draft: Tauri's `linux-ksni` feature talks to the tray over D-Bus and does deliver left
  and middle clicks. Compare both backends in the first tray change; menu-only must still work.

## mpv

- The Ubuntu 26.04 package ran, played CHAY and Kiss with `--ao=null`, and answered
  over JSON IPC with the flags the research lists. Real sound output was not tested.
- `--tls-verify` is off by default, so the explicit `yes` matters.
- Failure reporting: [chay-playback-stops.md](chay-playback-stops.md).

| Platform | How mpv arrives | Status |
|---|---|---|
| Ubuntu | dependency of our `.deb` ([Tauri: depends](https://v2.tauri.app/distribute/debian/)) | straightforward |
| macOS, personal | `brew install mpv` | fine for personal builds; GUI apps need the explicit Homebrew paths |
| macOS, public | bundled through [externalBin](https://v2.tauri.app/develop/sidecar/) with its libraries | real work: collect dylibs, sign each file, notarise; not tried |
| Windows | bundled or user-selected `mpv.exe` | last stage |

## Licences

- Ubuntu's mpv binary is distributed under GPL-3+ (its package copyright file). Upstream is GPL-2+, or
  LGPL-2.1+ without the GPL-only files, and
  [upstream does not recommend](https://github.com/mpv-player/mpv/blob/master/Copyright) an LGPL build of
  the command-line player.
- Depending on a separately installed mpv ships none of it. Bundling mpv means providing its licence
  texts and sources, and FFmpeg's. This is an engineering reading, not legal advice.

## Building and signing

- Tauri recommends building on the oldest supported base because of glibc: build in an Ubuntu 24.04
  container to support both 24.04 and 26.04.
- The [Apple Developer Program](https://developer.apple.com/programs/whats-included/) costs USD 99 per year.
- No Mac was available for this check, so nothing on macOS is verified.

### GitHub runners for a public repository

[Standard runners are free and unlimited](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
in public repositories, macOS included: `macos-15`, `macos-26` and `macos-latest` are arm64 (M1, 3 cores,
7 GB). Larger runners are always billed. `ubuntu-24.04` and `ubuntu-26.04` are available. Artifacts are
[kept for 90 days by default](https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization),
which is also the maximum for public repositories.

### Running on Apple Silicon without an Apple account

arm64 macOS requires some signature. Tauri's
[ad-hoc signature](https://v2.tauri.app/distribute/sign/macos/) (`"signingIdentity": "-"`) needs no account,
but does not remove the warning for downloaded applications.

| Case | What the user does |
|---|---|
| Built on the same Mac | install Xcode Command Line Tools, Rust, Node and `brew install mpv`; build; copy the app to Applications and open it. No warning is expected, because a local build is not marked as downloaded |
| Downloaded from GitHub | open the app once and dismiss the warning; System Settings → Privacy & Security → **Open Anyway** ([Apple](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac)), offered for about an hour; enter the password. Once per downloaded version |

Both paths must be confirmed on a real Mac. The warning for downloads stays until there is an Apple Developer
account and notarisation.
