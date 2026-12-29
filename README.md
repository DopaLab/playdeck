<p align="center">
  <a href="https://github.com/DopaLab/playdeck/releases/latest">
    <img src="docs/playdeck-862-hero.png" alt="Playdeck 8.6.2 — The launcher that gets out of your way. The creator's real 65-game library with a mixed portrait and landscape cover grid." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://github.com/DopaLab/playdeck/releases/download/v8.6.2/Playdeck-Setup-8.6.2.exe"><img src="https://img.shields.io/badge/Download_Playdeck_8.6.2-Windows_x64-E1FF46?style=for-the-badge&labelColor=202025" alt="Download Playdeck 8.6.2 for Windows x64"></a>
</p>
<p align="center">
  <a href="https://github.com/DopaLab/playdeck/releases/tag/v8.6.2">Release notes</a> ·
  <a href="https://github.com/DopaLab/playdeck/releases/download/v8.6.2/Playdeck-Setup-8.6.2.exe.sha256">SHA-256 checksum</a> ·
  <a href="https://github.com/DopaLab/playdeck/issues">Report a bug</a> ·
  <a href="https://ko-fi.com/fgtranime">Support on Ko-fi</a>
</p>

<p align="center"><b>No account. Local library and history. No permanently running launcher.</b></p>

## Why I made Playdeck

I wanted a launcher for the games already installed on my PC, not another storefront. I wanted to see my collection, remember the games I had played, discover updates to the games I cared about, and start playing without keeping a whole launcher running in the background.

So I built Playdeck. After more than three months of refining it, this is the launcher I actually use. Every screenshot here is from my own installed library.

| | What makes Playdeck different |
|:--|:--|
| **Your games, your way** | Add executables or shortcuts. Keep portrait and landscape covers in the same grid, with optional Steam artwork and designed fallbacks. |
| **Launch and leave** | The main app closes on a successful game launch. An optional session helper tracks the game and exits when it finishes. |
| **A library that remembers** | Keep artwork, playtime and your journey even after uninstalling a game. Relink moved installations without losing history. |
| **Everything together** | Playtime analytics, update awareness, news, discovery, screenshots, recording and instant replay in one interface. |

<details open>
<summary><b>Watch the 11-second visual tour</b></summary>
<p align="center"><img src="docs/playdeck-862-tour.gif" alt="Animated overview of five Playdeck feature screens: Library, Discovery, Activity, Archive and Capture." width="100%"></p>
<p align="center"><sub>Animated showcase of real screenshots, not a live gameplay recording.</sub></p>
</details>

---

## Inside Playdeck

### Know what's new

<img src="docs/playdeck-862-discovery.png" alt="Actual News and More Like This views showing Royal Order player reviews, library news and personalized Steam game recommendations." width="100%">

Follow publisher updates for your library, browse player reviews and gaming news, add your own RSS sources, and discover related games. Compare publisher release dates against your confirmed installation baseline. Playdeck tells you when to review a possible update; it does not automatically patch your local games.

### Your playtime. Your story.

<img src="docs/playdeck-862-activity.png" alt="Actual Play Pulse activity and player profile: daily playtime chart, active days, session count, foreground time and 90-day calendar." width="100%">

See 7-, 30- and 90-day activity, how much time a game was in the foreground, session history, calendar patterns, first and last played dates, and individual game journeys. Tracking is optional.

### Keep the games you finished

<img src="docs/playdeck-862-archive.png" alt="Actual archived library with cover art and playtime for uninstalled games." width="100%">

Archive a game without forgetting its artwork, history or identity. If you move or reinstall it, reconnect its location. Playdeck flags missing paths, empty folders and unavailable drives without deleting your installed game files.

### Keep the moments that matter

<img src="docs/playdeck-862-capture.png" alt="Actual searchable Screenshots tab showing grouped Noita and This Is the Police captures, video badges and favorites." width="100%">

Capture screenshots, record clips and enable instant replay when you need it. Find your captures by game, favorite, import, search and browse everything from one gallery. Recording and in-game overlay compatibility can vary across hardware and drivers.

---

## Get started

1. **[Download Playdeck-Setup-8.6.2.exe](https://github.com/DopaLab/playdeck/releases/download/v8.6.2/Playdeck-Setup-8.6.2.exe)** for Windows x64. The per-user installer includes .NET.
2. Install and optionally create a desktop shortcut.
3. Right-click a game executable or shortcut → **Add to Playdeck** (on Windows 11, check **Show more options**), or use the in-app Add game button.
4. Check the title and cover, then click the card to play.

The community build is unsigned; Windows may show a SmartScreen warning. Compare the installer against the [published SHA-256 checksum](https://github.com/DopaLab/playdeck/releases/download/v8.6.2/Playdeck-Setup-8.6.2.exe.sha256):

```powershell
Get-FileHash .\Playdeck-Setup-8.6.2.exe -Algorithm SHA256
```

<details>
<summary><b>More features and settings</b></summary>

- Mixed cover aspect ratios, search, favorites, sorting, pinned games, custom artwork and local-icon fallbacks.
- Separate utilities shelf; utilities do not create game sessions.
- Player profile, session CSV export, completion markers and recoverable library Trash.
- Cached metadata and news, saved-story reading offline, configurable sources and optional online lookups.
- Timeline of publisher updates, installation confirmations and checks; manual evidence and uncertain versions remain distinguishable.
- Library health checks, location repair, archives, capture filtering and imported media.
- Upgrade through the installer; standard Windows uninstall retains library and history. Back up your library and captures first.

</details>

<details>
<summary><b>Performance, privacy and compatibility</b></summary>

Playdeck uses native WPF, virtualized game cards, bounded artwork caches and indexed history. No boot service or always-running Playdeck process is needed. The optional game session observer runs during tracked sessions only. Historical measurements in [Performance](docs/PERFORMANCE.md) are not universal or current-version benchmarks.

Your library and play history stay on your machine. Online artwork, news, review and discovery options can contact Steam, publisher/CDN and configured RSS sources using game names or IDs. Games themselves may still require storefront accounts. Foreground time is an estimate based on foreground-window ownership, not proof of active input.

8.6.2 passed 188 workflow checks and 75 layout/keyboard checks under Wine. Native Windows install, in-game recording/replay, overlays and GPU/fullscreen scenarios still need broader real-world verification. Please report issues with your Windows version, hardware and steps to reproduce.

</details>

---

<img src="docs/playdeck-862-maker.png" alt="Built for my own library. Three months of building and refining." width="100%">

I've been working on this since September. The original development session alone recorded **134.5 million Codex tokens** over 98 days, including cached context. I kept coming back to fix little things: cover layouts, news fetching, playtime accuracy, the archive, and how much the launcher does in the background.

If you try it, I'd genuinely love to hear what works for you and what doesn't. [Open an issue](https://github.com/DopaLab/playdeck/issues), star the repo if you find it useful, or [support development](https://ko-fi.com/fgtranime).

<details>
<summary><b>Source and third-party notices</b></summary>

Version 8.6.2 is an installer-only release. The newer application source is private. The existing public source snapshot and GitHub's automatic source archives are older and do not reproduce 8.6.2. See the historical snapshot's [license](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md).

Product graphics use real application captures in AI-assisted promotional compositions; game art, names, reviews and publisher material belong to their respective owners. No endorsement is implied.

</details>
