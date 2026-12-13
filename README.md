<div align="center">

# Nuvio Prism

**Android TV media app with a local Beacon bridge for seamless Prism Home integration.**

[![Latest Release](https://img.shields.io/github/v/release/RowbineTech/Nuvio_Prism?style=for-the-badge&color=8A63D2&label=Release)](https://github.com/RowbineTech/Nuvio_Prism/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%20TV%20%7C%20Google%20TV-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/RowbineTech/Nuvio_Prism/releases/latest)
[![License](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)](LICENSE)
[![Companion](https://img.shields.io/badge/Launcher-Prism%20Home-5B8DEF?style=for-the-badge)](https://github.com/RowbineTech/prism-home)

[Download](#download--which-apk-should-i-pick) · [What's Included](#whats-included-over-upstream) · [Companion Launcher](#companion-launcher-prism-home) · [Credits & License](#credits--license)

</div>

---

## Download & Which APK Should I Pick?

Grab the matching APK from the [**latest GitHub Release**](https://github.com/RowbineTech/Nuvio_Prism/releases/latest) and sideload it onto your Android TV or Google TV device:

| APK Asset | Architecture | Recommended Devices |
| :--- | :--- | :--- |
| **`app-full-arm64-v8a-release.apk`** | 64-bit ARM (`arm64-v8a`) | NVIDIA Shield TV Pro, modern Android TV / Google TV boxes |
| **`app-full-armeabi-v7a-release.apk`** | 32-bit ARM (`armeabi-v7a`) | Many TCL / Sony / Humax TVs, Chromecast with Google TV, Fire TV Stick |
| **`app-full-universal-release.apk`** | Universal (all ABIs) | Use if you're unsure which architecture your TV runs |

> [!TIP]
> **Built-in updates:** Once installed, Nuvio Prism automatically checks `RowbineTech/Nuvio_Prism` for new releases so you can update directly from inside the app.

---

## What's Included Over Upstream

- **Prism Home Beacon Bridge (`content://com.nuvio.tv.prism.launcher/profiles`):**
  - Exposes profiles, avatars, seasonal avatar hats, and active profile switching to **Prism Home**.
  - Syncs **Continue Watching** state and custom **Collection folders** directly to the launcher.
  - **2-Way Watchlist (`My List`) Sync (`prism.5+`):** Bookmarking or removing a movie/show in either **Prism Home** or **Nuvio Prism** stays in sync per profile.
- **Device-Local TV Overscan Safe Zone (`Off / 3% / 5%`):**
  - Located under **Settings → Layout → Sidebar → TV Overscan Safe Zone**.
  - Insets menus away from cropped TV edges on older 1080p displays while keeping full-screen video playback 100% edge-to-edge.
  - Stored device-locally so enabling overscan padding on one TV never shrinks the UI on another TV in your cloud profile.
- **Instant Launch:** Startup splash screen is disabled by default for faster transitions from **Prism Home**.

---

## Companion Launcher: Prism Home

Nuvio Prism pairs with [**Prism Home**](https://github.com/RowbineTech/prism-home) — a Liquid Glass Android TV launcher featuring:
- Full-bleed TMDB Hero & smoked Apple TV-style dock
- Unified **My List**, **Continue Watching**, and **Collections** synced with Nuvio Prism
- Cold-boot Profile Picker, strict **Kids Mode**, **Studio/Network logo pills**, and **Quick Switch**

---

## Credits & License

- **Package ID:** `com.nuvio.tv.prism`
- **Upstream:** Built on [Nuvio Arc](https://github.com/ysosrs123/NuvioTV-Fork) and [NuvioTVbeacon](https://github.com/antgash/NuvioTVbeacon).
- **License:** [GNU GPL v3](LICENSE)
