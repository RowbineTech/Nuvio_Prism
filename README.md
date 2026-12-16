<div align="center">

# Nuvio Prism

**Android TV media app with a local Beacon bridge for seamless Prism Home integration.**

[![Latest Release](https://img.shields.io/github/v/release/RowbineTech/Nuvio_Prism?style=for-the-badge&color=8A63D2&label=Release)](https://github.com/RowbineTech/Nuvio_Prism/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%20TV%20%7C%20Google%20TV-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/RowbineTech/Nuvio_Prism/releases/latest)
[![License](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)](LICENSE)
[![Companion](https://img.shields.io/badge/Launcher-Prism%20Home-5B8DEF?style=for-the-badge)](https://github.com/RowbineTech/Prism_Home)

[Download](#download--which-apk-should-i-pick) · [What's Included](#whats-included-over-upstream) · [Companion Launcher](#companion-launcher-prism-home) · [Credits & License](#credits--license)

</div>

---

## Download & Which APK Should I Pick?

The latest public build is **`1.2.0-arc.6.1+prism.6`**. Download the matching APK from the [latest GitHub Release](https://github.com/RowbineTech/Nuvio_Prism/releases/latest):

| APK Asset | Architecture | Recommended Devices |
| :--- | :--- | :--- |
| **`app-full-arm64-v8a-release.apk`** | 64-bit ARM (`arm64-v8a`) | NVIDIA Shield TV Pro and modern Android TV / Google TV boxes |
| **`app-full-armeabi-v7a-release.apk`** | 32-bit ARM (`armeabi-v7a`) | Many TCL / Sony / Humax TVs and older ARM devices |
| **`app-full-universal-release.apk`** | Universal | Use if you're unsure which architecture your TV uses |

> [!TIP]
> Once installed, Nuvio Prism checks `RowbineTech/Nuvio_Prism` for updates.

---

## What's Included Over Upstream

- **Prism Home Beacon Bridge (`content://com.nuvio.tv.prism.launcher/profiles`):** Exposes profiles, avatars, active profile switching, Continue Watching, Scout recommendations, and collection folders to Prism Home.
- **Two-Way Watchlist Sync (`prism.5+`):** Bookmarking or removing a title in either Prism Home or Nuvio Prism stays synchronized per profile.
- **Scout Refresh Sync (`prism.6+`):** Supports forced rebuild IPC, five-minute rebuild throttling, taste-history rebuilds, and launcher push notifications.
- **Device-Local TV Overscan Safe Zone (`Off / 3% / 5%`):** Configured under **Settings → Layout → Sidebar → TV Overscan Safe Zone** and kept separate from cloud profile settings.
- **Instant Launch:** Startup splash screen is disabled by default for faster launches from Prism Home.
- **Upstream Base:** Based on Nuvio Arc `1.2.0-arc.6.1`.

---

## Companion Launcher: Prism Home

Nuvio Prism pairs with [Prism Home](https://github.com/RowbineTech/Prism_Home), including:
- Full-bleed TMDB Hero and Scout recommendations
- Unified `My List`, Continue Watching, and Collections
- Cold-boot profile picker and strict Kids Mode
- Studio/Network logo pills and Quick Switch

---

## Credits & License

- **Package ID:** `com.nuvio.tv.prism`
- **Source/build pipeline:** [RowbineTech/NuvioPrism-source](https://github.com/RowbineTech/NuvioPrism-source)
- **Upstream:** Built on [Nuvio Arc](https://github.com/ysosrs123/NuvioTV-Fork) and [NuvioTVbeacon](https://github.com/antgash/NuvioTVbeacon).
- **License:** [GNU GPL v3](LICENSE)
