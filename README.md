<p align="right">
  <strong>English</strong> &bull; <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <img src="assets/branding/poster-1-ecosystem.png" alt="ONYX — One Ecosystem. Every Device." width="100%" />
</p>

<h1 align="center">ONYX</h1>
<p align="center">
  <strong>ONE ECOSYSTEM. EVERY DEVICE.</strong><br/>
  Pure AMOLED Media, Vault &amp; Download Studio for Windows &amp; Android.
</p>

<p align="center">
  <a href="https://github.com/onyx-ecosystem/ONYX/releases/download/v2.0.0/ONYX-Desktop-v2.0.0-Windows-x64.exe">
    <img src="https://img.shields.io/badge/Download%20Windows%20x64-v2.0.0%20(30.98%20MB)-000000?style=for-the-badge&logo=windows&logoColor=FFFFFF" alt="Download ONYX Desktop for Windows" />
  </a>
  &nbsp;
  <a href="https://github.com/onyx-ecosystem/ONYX/releases/download/v2.0.0/ONYX-Mobile-v2.0.0-arm64-v8a.apk">
    <img src="https://img.shields.io/badge/Download%20Android%20ARM64-v2.0.0%20(13.15%20MB)-141418?style=for-the-badge&logo=android&logoColor=FFFFFF" alt="Download ONYX Mobile for Android" />
  </a>
</p>

<p align="center">
  <a href="#why-onyx">Why ONYX?</a> &bull;
  <a href="#downloads">Downloads</a> &bull;
  <a href="#onyx-desktop--windows">Desktop</a> &bull;
  <a href="#onyx-mobile--android">Mobile</a> &bull;
  <a href="#installation--verification">Verification</a> &bull;
  <a href="#changelog">Changelog</a> &bull;
  <a href="#disclaimer">Disclaimer</a>
</p>

---

## Why ONYX?

| Feature | **ONYX** | Raw `yt-dlp` CLI | Ad-Supported Downloaders |
| :--- | :---: | :---: | :---: |
| **Native UI, Queue &amp; Playlist Picker** | Yes | CLI only | Cluttered / Ads |
| **Windows Desktop + Android Mobile** | Unified Ecosystem | Desktop / Termux | Fragmented |
| **Built-In FFmpeg Studio &amp; Vault** | Yes | Manual commands | Paywalled |
| **Local-Only (No Ads, No Accounts)** | Yes | Yes | Rarely |

- **No terminal friction:** Everything `yt-dlp` and `FFmpeg` do—playlists, quality inspection, batch queues, audio extraction, and compression—inside a clean, fast native UI.
- **No ads, bloat, or cloud accounts:** 100% local execution with a minimalist Pure AMOLED (`#000000`) &amp; Pearl Light interface and full English (LTR) / Arabic (RTL) support.
- **Built for both devices:** One consistent media studio experience across Windows Desktop (`30.98 MB` portable EXE) and Android (`13.15 MB` ARM64 APK with Media3 players and an encrypted Vault).

---

## Downloads

All official ONYX binaries are distributed exclusively through **[GitHub Releases](https://github.com/onyx-ecosystem/ONYX/releases/tag/v2.0.0)**.

| Product | Platform | Architecture | Size | Signing Status | Direct Download |
| :--- | :--- | :--- | ---: | :--- | :--- |
| **ONYX Desktop v2.0.0** | Windows 10 / 11 | `x64` (Portable EXE) | 30.98 MB | Unsigned *(independent build)* | **[ONYX-Desktop-v2.0.0-Windows-x64.exe](https://github.com/onyx-ecosystem/ONYX/releases/download/v2.0.0/ONYX-Desktop-v2.0.0-Windows-x64.exe)** |
| **ONYX Mobile v2.0.0** | Android 7.0+ (API 24–36) | `arm64-v8a` (64-bit APK) | 13.15 MB | Signed *(ONYX Release Key)* | **[ONYX-Mobile-v2.0.0-arm64-v8a.apk](https://github.com/onyx-ecosystem/ONYX/releases/download/v2.0.0/ONYX-Mobile-v2.0.0-arm64-v8a.apk)** |

> **About Code Signing &amp; Antivirus Warnings:**  
> - **Android APK:** Signed with ONYX's release certificate (`CN=Abdulrhman Elghareeb, OU=ONYX Mobile, O=ONYX Ecosystem`).  
> - **Windows EXE:** Currently unsigned (no paid Authenticode certificate yet), so Windows SmartScreen or some antivirus engines may show a generic warning on first run. Always verify the SHA-256 checksum below or inspect the hash on VirusTotal before running.

---

## ONYX Desktop — Windows

<p align="center">
  <img src="assets/screenshots/desktop/desktop-home-amoled.png" alt="ONYX Desktop — Pure AMOLED Home" width="100%" />
</p>

**ONYX Desktop** is a lightweight Windows media studio packaged as a single **30.98 MB** portable executable. It supports crisp High-DPI scaling across **100%, 125%, 150%, and 200%** Windows display settings, an event-driven download queue, a background-indexed Media Library, and an integrated FFmpeg Media Studio.

### Desktop Highlights
- **Multi-Platform Extraction** — Supports YouTube, TikTok, Instagram, X / Twitter, Facebook / Reels, Reddit, SoundCloud, Pinterest, and additional `yt-dlp`-compatible sites.
- **Playlist &amp; Quality Inspector** — Preview single videos or playlists, filter items by title, and choose Video (`best`, `2160p` 4K, `1440p`, `1080p`, `720p`, `480p`, `360p`) or Audio (`320`–`128 kbps` MP3).
- **Download Queue** — Live progress, speed, and ETA with filter chips, Pause All, Resume All, Retry, Clear Completed, and system tray notifications.
- **Media Library** — Non-blocking background directory scan with live filename search, size/date metadata, one-click playback, and folder reveal.
- **FFmpeg Media Studio** — Extract 320 kbps MP3 audio, convert to H.264/AAC MP4, create animated GIFs, and compress videos to 25 MB.
- **Browser Cookies &amp; SponsorBlock** — Optional cookie import from Chrome, Edge, Firefox, or Brave, plus SponsorBlock integration.
- **AMOLED Dark, Pearl Light &amp; Arabic RTL** — Instant theme and language switching with synchronized Windows title bar.

---

## ONYX Mobile — Android

<p align="center">
  <img src="assets/branding/poster-3-mobile.png" alt="ONYX Mobile — Official Promotional Poster" width="100%" />
</p>

**ONYX Mobile** is a minimalist Android media studio crafted in **Pure AMOLED Black (`#000000`)** and **Liquid Glass** translucency. It combines multi-platform downloading, three integrated native media players, on-device FFmpegKit tools, and an **AES-256-GCM** hardware-backed Private Vault.

### Mobile Highlights
- **Pure AMOLED + Liquid Glass UI** — `#000000` OLED canvas with GPU Haze blur on Android 12+, floating bottom dock, Pearl Light theme, and instant **Arabic (RTL)** / **English (LTR)** switching.
- **Multi-Platform Extraction &amp; Share Sheet** — 10 native platform plugins plus direct Android Share-Sheet support (`Send` / `Send Multiple`).
- **Three Integrated Native Media Players**:
  - **Video Player (Media3 ExoPlayer)** — Playback speed, subtitle &amp; audio tracks, Picture-in-Picture (PiP), and resume playback.
  - **Background Audio Player (`MediaSessionService`)** — Lock-screen &amp; notification controls, playlists, queue, favorites, and history.
  - **Gesture Image &amp; Live Photo Viewer** — Pinch-to-zoom gallery viewing.
- **On-Device FFmpegKit Tools** — Extract 320 kbps MP3 audio, compress video with H.264, edit container metadata tags, and export library JSON backups.
- **Hardware-Backed Private Vault** — Android Keystore **AES-256-GCM** encrypted media vault with PBKDF2 PIN lockout protection.

---

## Ecosystem Comparison

| Capability | ONYX Desktop (Windows) | ONYX Mobile (Android) |
| :--- | :---: | :---: |
| **Pure AMOLED (`#000000`) &amp; Pearl Light** | Yes | Yes |
| **English (LTR) &amp; Arabic (RTL)** | Yes | Yes |
| **Multi-Platform Extraction** | 8+ platforms + `yt-dlp` | 10 native plugins + Share Sheet |
| **Playlist Inspection &amp; Batch Queue** | Yes | Yes |
| **FFmpeg Media Tools** | MP3 320k, MP4, GIF, 25 MB Compress | MP3 320k, H.264 Compress, Tag Editor |
| **Built-In Video / Audio / Image Players** | Opens system player | Integrated Media3 Video, Audio &amp; Image Viewer |
| **Hardware-Backed Encrypted Vault** | — | AES-256-GCM (Android Keystore) |

---

## Installation &amp; Verification

### SHA-256 Checksums &amp; VirusTotal Lookup

| File | SHA-256 Checksum | VirusTotal |
| :--- | :--- | :--- |
| `ONYX-Desktop-v2.0.0-Windows-x64.exe` | `36ce80eab13ef9731dbc207a38a2213065e3125e43f67fd0964f44b710f42bce` | [View Hash](https://www.virustotal.com/gui/file/36ce80eab13ef9731dbc207a38a2213065e3125e43f67fd0964f44b710f42bce) |
| `ONYX-Mobile-v2.0.0-arm64-v8a.apk` | `b17c92a4c15b9e888942d7cfd5d5676d1cba9e6637cade3e2706efcd58c95d78` | [View Hash](https://www.virustotal.com/gui/file/b17c92a4c15b9e888942d7cfd5d5676d1cba9e6637cade3e2706efcd58c95d78) |

### Windows (ONYX Desktop)
- **Requirements:** Windows 10 or Windows 11 (64-bit), 256 MB RAM, ~50 MB free disk space. FFmpeg is recommended for 1080p/4K merging and FFmpeg Studio (`winget install Gyan.FFmpeg`, or place `ffmpeg.exe` &amp; `ffprobe.exe` in a `bin/` folder next to the executable).
- **Verify in PowerShell:**
  ```powershell
  Get-FileHash .\ONYX-Desktop-v2.0.0-Windows-x64.exe -Algorithm SHA256
  ```
- Double-click the executable to launch (portable—no installer required).

### Android (ONYX Mobile)
- **Compatibility:** Android 7.0 Nougat (API 24) through Android 16 (API 36); `arm64-v8a` (64-bit).
- **Permissions Explained:**
  - `INTERNET` / `ACCESS_NETWORK_STATE`: Analyze links and download media.
  - `READ_MEDIA_VIDEO` / `AUDIO` / `IMAGES` *(or legacy storage on Android ≤ 12)*: Display and play downloaded files in Library.
  - `FOREGROUND_SERVICE` (`DATA_SYNC` &amp; `MEDIA_PLAYBACK`): Keep active downloads and background audio playback running when minimized.
  - `POST_NOTIFICATIONS` &amp; `WAKE_LOCK`: Show download progress, playback controls, and prevent interruptions during active transfers.
- **Verify &amp; Install:**
  ```bash
  sha256sum ONYX-Mobile-v2.0.0-arm64-v8a.apk
  ```
  Open the `.apk` on your Android device and allow installation from your browser/file manager if prompted (*Settings → Install unknown apps*).

---

## Changelog

### v2.0.0 (2026-12-04)
- **ONYX Desktop:** High-DPI (`PassThrough`) 100%–200% scaling, custom vector icons, native Windows dark title bar sync, event-driven queue worker, async Media Library scanner, optimized 30.98 MB portable EXE, AMOLED/Pearl themes, and Arabic RTL.
- **ONYX Mobile:** Pure AMOLED + Liquid Glass UI, Media3 ExoPlayer &amp; background Audio `MediaSessionService`, on-device FFmpegKit tools, AES-256-GCM hardware Vault, Pearl Light theme, Arabic RTL, and signed ARM64 release APK (13.15 MB).

---

## Troubleshooting

- **Desktop — Missing FFmpeg:** Run `winget install Gyan.FFmpeg` or place `ffmpeg.exe` and `ffprobe.exe` in a `bin/` folder next to `ONYX-Desktop-v2.0.0-Windows-x64.exe`.
- **Desktop — Site login / verification prompt:** Open **Settings → Browser Cookies** and select your browser (`chrome`, `edge`, `firefox`, or `brave`).
- **Mobile — "App not installed":** Confirm your device supports `arm64-v8a` and uninstall any older debug build before installing the signed release APK.
- **Found a bug?** Open an issue on the **[Issues tab](https://github.com/onyx-ecosystem/ONYX/issues)**.

---

## Disclaimer

ONYX is intended strictly for **personal archiving, offline access, and managing media that you own, have created, or have explicit permission to download** (such as Creative Commons or public-domain content). Users are solely responsible for complying with applicable copyright laws and the Terms of Service of any third-party platform.

---

<p align="center">
  <sub>Created by Abdulrhman Elghareeb &bull; ONYX &bull; <a href="SECURITY.md">Security Policy</a> &bull; <a href="LICENSE">Binary License</a> &bull; <a href="README.ar.md">العربية</a></sub>
</p>
