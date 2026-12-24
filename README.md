<div align="center">

<img src="assets/isaihub-overview-4k.svg" alt="ISAIHUB 4K product artwork: music playback and Song Studio" width="100%" />

# ISAIHUB 2.0.2

### Music, shaped around the way you listen

**A free music player for Android phones and Windows PCs.**

Created and published by **ANBU SELVAN**.

**Version 2.0.2** · Signed Android release · Self-signed Windows installers

[Android APK](https://github.com/ANBU-SELVAN-1907/ISAIHUB-Downloads/releases/download/v2.0.2/ISAIHUB-2.0.2.apk) · [Windows EXE](https://github.com/ANBU-SELVAN-1907/ISAIHUB-Downloads/releases/download/v2.0.2/ISAIHUB.Setup.2.0.2.exe) · [Windows MSI](https://github.com/ANBU-SELVAN-1907/ISAIHUB-Downloads/releases/download/v2.0.2/ISAIHUB.2.0.2.msi) · [Release notes](https://github.com/ANBU-SELVAN-1907/ISAIHUB-Downloads/releases/latest)

</div>

---

## Project overview

ISAIHUB is an independent music player built for Android and Windows. It brings browsing, playback, queue and library controls, lyrics, and personal sound adjustments into one app. The interface is designed to feel at home on a phone or a desktop, with configurable color themes and translucent surfaces.

A central feature is **Song Studio**: open a track’s three-dot menu to adjust how that particular track sounds. Pitch, tempo, equalizer bands, bass, treble, preamp, and left-right balance can be tuned separately and the track’s profile is saved on the device.

This repository is the public project overview and download page. It contains release information and visual assets; it does not include ISAIHUB application source code.

## App artwork

The artwork below is vector-based and rendered at **3840 × 2160 (4K)**. It is promotional concept art illustrating the app’s visual direction and Song Studio controls, not a captured screenshot of a running app.

<div align="center">
<img src="assets/isaihub-song-studio-4k.svg" alt="4K Song Studio concept artwork illustrating per-track pitch, tempo, equalizer, and tone controls" width="100%" />
</div>

[Download the 4K overview artwork](assets/isaihub-overview-4k.svg) · [Download the 4K Song Studio artwork](assets/isaihub-song-studio-4k.svg)

## Download ISAIHUB 2.0.2

**Android** — Install over 2.0.1 or the public ISAIHUB Dev 2.0.0 build to keep its data. Android 9 and later use the new release key through signing key rotation. Android 8 uses the 2.0.0 key. The app keeps the Android identifier `com.isaihub.dev` for continuity. Version 1.9.3 stays separate. If you still have it, export settings and listening history before removing it. Use **Settings → Import data** to load a saved backup.

**Upgrading Windows from 1.9.3?** Keep your existing installation and back up your profile. Version 2.0.2 looks for older themes, glass and motion settings and Song Studio presets on first launch. It keeps newer preferences. Recovery depends on the old data still being present.

**Windows** — Choose one installer and keep the same type when updating. Back up important files first. The app and installers carry timestamped, self-signed ISAIHUB Project signatures. Windows may show an unknown publisher or SmartScreen warning. Keep security protections enabled. The release notes include the certificate fingerprints.

| Platform | Direct download |
| --- | --- |
| Android 8 or later | [Universal APK](https://github.com/ANBU-SELVAN-1907/ISAIHUB-Downloads/releases/download/v2.0.2/ISAIHUB-2.0.2.apk) |
| Windows x64 | [EXE setup](https://github.com/ANBU-SELVAN-1907/ISAIHUB-Downloads/releases/download/v2.0.2/ISAIHUB.Setup.2.0.2.exe) |
| Windows x64 | [MSI installer](https://github.com/ANBU-SELVAN-1907/ISAIHUB-Downloads/releases/download/v2.0.2/ISAIHUB.2.0.2.msi) |

[SHA-256 checksums](https://github.com/ANBU-SELVAN-1907/ISAIHUB-Downloads/releases/download/v2.0.2/SHA256SUMS.txt)

### Changes in 2.0.2

- Windows recovers supported local preferences from older profiles without overwriting newer settings.
- Android keeps the 2.x package and signing keys for in-place updates.

### Playback and offline features

- On Windows, open **Share audio** to send the same music mix to multiple available outputs. Adjust each output's delay to compensate for Bluetooth latency.
- On Android, tap the headphones icon on Home to open the system output controls. Simultaneous playback depends on phone and headset support.
- Create playlists from multiple files, open local MP3s and videos, and save authorized direct HTTPS media links for offline playback. Online playlist entries still require a connection.

Both Windows installers passed clean installation and upgrades from 1.9.3 and 2.0.1 in disposable Windows environments. Physical multi-headset playback depends on hardware and system support.

## What ISAIHUB includes

### Listening and discovery

- In-app browsing and playback for supported music sources.
- Queue and library tools, lyrics where available, and familiar playback controls.
- Responsive layouts for phone, tablet, and desktop-sized screens.
- Desktop media-key support.

### Personal sound with Song Studio

Song Studio is available in the three-dot menu for a track. It offers:

- Independent pitch and playback-speed controls.
- A 10-band equalizer.
- Bass, treble, preamp, and stereo balance controls.
- A separate saved profile for each track, stored locally on the device.
- Gain handling intended to help reduce clipping when several boosts are applied.

Large adjustments can change sound quality or cause distortion; results also depend on the source and playback device.

### Appearance and interaction

- Four selectable accent themes: Champagne, Jade, Iris, and Rose.
- Dark surfaces with translucent layers.
- Compact, responsive controls and restrained motion across phone and desktop layouts.
- A consistent player identity across Android and Windows.

## What makes it useful

ISAIHUB puts per-track sound shaping close to playback, so a listener can tune one song without applying the same equalizer profile to every track. The phone and Windows versions share the same product direction, and the app does not require an ISAIHUB account, subscription, browser extension, or paid unlock for its core experience.

The app is free to download and use. Some third-party providers may have their own account, availability, region, or usage requirements. Those are set by the provider, not by ISAIHUB.

## Clear scope and limitations

- ISAIHUB is a music player and interface; it is not a promise of a licensed or unlimited music catalogue.
- Music availability, audio quality, lyrics, and playback behavior depend on supported sources, network conditions, device support, and the source’s terms.
- ISAIHUB does not own third-party recordings, artwork, or service marks and does not grant rights to copy or redistribute them.
- ISAIHUB is an independent project created and published by **ANBU SELVAN**. It is not affiliated with YouTube, Google, Apple, Spotify, or other music providers.
- The files offered here are installation packages, not an extension or a request to connect an extension.

## Project authorship

**ISAIHUB is created and published by ANBU SELVAN.** This downloads repository is maintained for the project’s public overview and release files. The application source is not distributed from this public repository. Third-party components and any bundled notices remain subject to their respective licenses.

## Release verification

Each release includes a SHA-256 checksum file. After downloading, compare the installer’s SHA-256 hash with the corresponding entry in SHA256SUMS.txt before installing.

---

<div align="center">

**ISAIHUB · Created and published by ANBU SELVAN**

[Get the latest Android and Windows downloads](https://github.com/ANBU-SELVAN-1907/ISAIHUB-Downloads/releases/latest)

</div>
