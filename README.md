<div align="center">

<img src=".github/assets/banner.png" width="100%" alt="Boundless Player: movies, series and anime">

**Movies, series and anime, one player.**

On iPhone, iPad, Mac, Windows and Android.

<p>
  <a href="https://apps.apple.com/app/id6834789063"><img src=".github/assets/buttons/app-store.svg" height="56" alt="Download on the App Store"></a>
</p>

<p>
  <a href="https://github.com/BoundlessReader/BoundlessPlayer/releases/latest"><img src=".github/assets/buttons/mac-dmg.svg" height="46" alt="Download the Mac app (DMG)"></a>
  &nbsp;
  <a href="https://github.com/BoundlessReader/BoundlessPlayer/releases/latest"><img src=".github/assets/buttons/windows-exe.svg" height="46" alt="Download the Windows app (installer)"></a>
  &nbsp;
  <a href="https://github.com/BoundlessReader/BoundlessPlayer/releases/latest"><img src=".github/assets/buttons/android-apk.svg" height="46" alt="Download the Android app (APK)"></a>
</p>

[![Latest release](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FBoundlessReader%2FBoundlessPlayer%2Fbadges%2Frelease.json&style=flat-square&labelColor=141415&color=D9B25A)](https://github.com/BoundlessReader/BoundlessPlayer/releases/latest)
[![Downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FBoundlessReader%2FBoundlessPlayer%2Fbadges%2Fdownloads.json&style=flat-square&labelColor=141415&color=D9B25A)](https://github.com/BoundlessReader/BoundlessPlayer/releases)
[![Discord](https://img.shields.io/badge/Discord-join-D9B25A?style=flat-square&logo=discord&logoColor=ECE7DB&labelColor=141415)](https://discord.gg/BDbk4AYV72)
[![Website](https://img.shields.io/badge/boundless.moe-visit-D9B25A?style=flat-square&labelColor=141415)](https://boundless.moe/player)

[Download](#download) · [What's in it](#whats-in-it) · [Docs](https://boundless.moe/docs/player/overview) · [Report a bug](https://github.com/BoundlessReader/BoundlessPlayer/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/BoundlessReader/BoundlessPlayer/issues/new?template=feature_request.yml)

</div>

<br>

Boundless Player plays what you point it at: the sources you add and your own video files. Open Films is built in, so there is something to watch from the first launch.

<table align="center" width="100%">
  <tr>
    <td align="center" width="33%"><img src=".github/assets/screens/01-library.jpg" width="100%" alt="Library with a Continue card"><br><sub><b>Library</b><br>Pick up where you stopped</sub></td>
    <td align="center" width="33%"><img src=".github/assets/screens/02-title.jpg" width="100%" alt="A film's title page"><br><sub><b>Title page</b><br>Every title gets its own</sub></td>
    <td align="center" width="33%"><img src=".github/assets/screens/03-episodes.jpg" width="100%" alt="A show's episode list"><br><sub><b>Episodes</b><br>Seasons, progress, downloads</sub></td>
  </tr>
  <tr>
    <td align="center" colspan="3"><img src=".github/assets/screens/04-player.jpg" width="100%" alt="The player on an iPad"><br><sub><b>Player</b><br>Controls that stay out of the way</sub></td>
  </tr>
</table>

<p align="center"><sub>These screens show the 2.0 design, out now for Mac, Windows and Android. iPhone and iPad stay on 1.2.4 for now. Titles and art are invented.</sub></p>

### New in 2.0: Mint

For Mac, Windows and Android.

- Ten metal accents, Gold by default, with a matching app icon for each on Android.
- Dark, True Black and Light themes, or follow the system.
- English, Spanish, French, Brazilian Portuguese, Indonesian, Turkish and Russian, or the device language.
- Desktop layouts on Mac and Windows, with a sidebar that folds and resizes.
- The glass look is gone.

<a name="download"></a>
<p><img src=".github/assets/readme/heading-download.svg" height="40" alt="Download"></p>

| Platform | Get it |
| --- | --- |
| **iPhone and iPad** | [App Store](https://apps.apple.com/app/id6834789063), for iOS and iPadOS 17 or later |
| **Mac** | The DMG from [the latest release](https://github.com/BoundlessReader/BoundlessPlayer/releases/latest). Signed and notarized by Apple, for Apple silicon (M1 or newer) and macOS 14 or later. It updates itself |
| **Windows** | The `-windows-x64-setup.exe` from [the latest release](https://github.com/BoundlessReader/BoundlessPlayer/releases/latest), for Windows 10 (version 1809 or later) or Windows 11, 64 bit. It is a small setup that downloads and checks the installer, and installs for your user, with no administrator rights. It is not code signed yet, so SmartScreen may warn the first time: choose More info, then Run anyway. The `.msi` next to it is the same installer, for a PC without internet, IT and the command line |
| **Android** | The APK from [the latest release](https://github.com/BoundlessReader/BoundlessPlayer/releases/latest), for Android 8.0 or later. `arm64` suits most phones, `universal` works on any |

Updating from an earlier version keeps your library, progress and settings. Each release lists checksums in `SHA256SUMS.txt`.

### Mac, from Terminal

```bash
bash <(curl -fsSL "https://raw.githubusercontent.com/BoundlessReader/BoundlessPlayer/main/install.sh")
```

This installs or updates Boundless Player in /Applications and checks the download against the checksum GitHub publishes for it. Add `--demo` to preview the installer without installing anything. The script is [install.sh](install.sh), so you can read it first.

### Windows, from PowerShell

```powershell
irm https://raw.githubusercontent.com/BoundlessReader/BoundlessPlayer/main/install.ps1 | iex
```

This installs or updates Boundless Player for your account and checks the installer against the published checksum. The script is [install.ps1](install.ps1).

<a name="whats-in-it"></a>
<p><img src=".github/assets/readme/heading-whats-in-it.svg" height="40" alt="What's in it"></p>

<table width="100%">
  <tr>
    <td width="50%"><img src=".github/assets/readme/feature-player.svg" width="100%" alt="A real player: AirPlay or Chromecast, Picture in Picture, speed, servers and quality"></td>
    <td width="50%"><img src=".github/assets/readme/feature-subtitles.svg" width="100%" alt="Subtitles: SRT, VTT and ASS, and audio tracks"></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/readme/feature-titles.svg" width="100%" alt="Title pages: logo, backdrop, cast, stills and more like this"></td>
    <td width="50%"><img src=".github/assets/readme/feature-library.svg" width="100%" alt="Library: categories, filters, history, updates, upcoming releases and statistics"></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/readme/feature-together.svg" width="100%" alt="Watch Together: joining is free, hosting a room needs a host key"></td>
    <td width="50%"><img src=".github/assets/readme/feature-offline.svg" width="100%" alt="Offline: downloads and your own video files"></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/readme/feature-tracking.svg" width="100%" alt="Tracking: AniList, MyAnimeList, Kitsu, Shikimori and Bangumi"></td>
    <td width="50%"><img src=".github/assets/readme/feature-privacy.svg" width="100%" alt="Privacy: App Lock, parental controls and Source Safety"></td>
  </tr>
</table>

Also in the app:

- **Browse.** A hero, feeds, genres, ranked rails and one catalogue across your sources.
- **What the databases say.** Scores, awards, budget, box office and release dates from IMDb, TMDB, TVmaze, Wikidata, Wikipedia and AniList.
- **Sync and backup.** Your library and place follow you through your account, iCloud and Google Drive backup.
- **Widgets and streaks.** Continue watching in one tap, and a streak with reminders.

<a name="help"></a>
<p><img src=".github/assets/readme/heading-help.svg" height="40" alt="Help and feedback"></p>

- **Something broken?** [Open a bug report](https://github.com/BoundlessReader/BoundlessPlayer/issues/new?template=bug_report.yml). The error log in Settings helps a lot.
- **A video will not play?** [Report a playback problem](https://github.com/BoundlessReader/BoundlessPlayer/issues/new?template=playback_problem.yml).
- **Have an idea?** [Suggest a feature](https://github.com/BoundlessReader/BoundlessPlayer/issues/new?template=feature_request.yml).
- **Questions and chat:** [Discussions](https://github.com/BoundlessReader/BoundlessPlayer/discussions) or [Discord](https://discord.gg/BDbk4AYV72).
- **Anything private:** support@boundless.moe.

Please search existing issues first, and add a thumbs up to the one that matches yours rather than opening a new one.

<a name="about"></a>
<p><img src=".github/assets/readme/heading-about.svg" height="40" alt="About this repo"></p>

This repository hosts release builds, release notes and issue tracking. The source code is not public.

Security issues should be reported privately, see [SECURITY.md](SECURITY.md).

Data on title pages comes from IMDb through Cinemeta, TMDB, TVmaze, Wikidata, Wikipedia and AniList. This product uses the TMDB API but is not endorsed or certified by TMDB.

<div align="center">
<sub><a href="https://boundless.moe/privacy">Privacy</a> · <a href="https://boundless.moe/terms">Terms</a> · © Boundless. All rights reserved.</sub>
</div>
