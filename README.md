<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

<img src="docs/music-magic-mark.svg" alt="Music Magic app icon" width="112" />

# Music Magic — Android MP3·FLAC tag editor & local music player

**Android audio metadata (ID3 tag) editor and local music player** built with Kotlin and Jetpack Compose.<br />
Edit tags, album art, and lyrics of real music files such as MP3, FLAC, M4A, and WAV, and play music stored on the device.

<p>
  <a href="https://github.com/homesweetlove/Music_Magic-/actions/workflows/android.yml"><img alt="Android CI" src="https://github.com/homesweetlove/Music_Magic-/actions/workflows/android.yml/badge.svg" /></a>
  <img alt="Android 10 or later" src="https://img.shields.io/badge/Android-10%2B%20(API%2029)-3DDC84?logo=android&logoColor=white" />
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.3.21-7F52FF?logo=kotlin&logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white" />
  <img alt="Media3" src="https://img.shields.io/badge/Media3-1.5.1-FF6F00" />
  <img alt="Source version 1.2.0" src="https://img.shields.io/badge/Source-v1.2.0-0A84FF" />
  <img alt="Debug-signed preview" src="https://img.shields.io/badge/Release%20APK-Debug%20preview-64748B" />
</p>

<a href="https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk"><img alt="Android APK 다운로드 / Download Android APK" src="https://img.shields.io/badge/Android%20APK-Download%20%2F%20다운로드-0A84FF?style=for-the-badge&logo=android&logoColor=white" /></a>

[Direct APK download](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk) · [Release notes](https://github.com/homesweetlove/Music_Magic-/releases/tag/v1.0.0-liquid-ui)

> **APK note:** The published `v1.0.0-liquid-ui` APK is the older editor preview. `main` source is **1.2.0** (Liquid Morph, cover editor, high-resolution WAV, playlists), and an APK for this version has not been published as a release yet. Build 1.2.0 yourself from [Quickstart](#quickstart) below.

[Features](#features) · [How it works](#how-it-works) · [Quickstart](#quickstart) · [Install](#install) · [Safety](#safety--limits) · [Tech Stack](#tech-stack) · [Structure](#repository-structure)

</div>

---

<a id="features"></a>
## Features

Music Magic writes **metadata into the actual audio file** instead of only changing what the app displays. Saving overwrites the selected source document by default.

| | Feature |
| :--- | :--- |
| **MP3·FLAC tag editing** | Edit title, artist, album, album artist, genre, year and track number. A cover-only change can be saved, and blank title or artist is allowed. |
| **Album art editor** | Embed or remove artwork; square center crop, 1–3× zoom, 90° rotation, PNG or JPEG output, with the real encoded MIME stored in the tag. |
| **WAV artwork** | Writes an ID3v2.3/APIC front-cover chunk into ordinary RIFF WAV without re-encoding samples, then re-reads it to verify. |
| **High-res WAV/FLAC** | Tags 16/24/32-bit integer PCM WAV in place. If WAV artwork cannot be saved, a new FLAC is written with the device encoder and its STREAMINFO bit depth is checked; the original WAV is kept. Float PCM and multichannel sources are not auto-converted. |
| **Lyrics** | Edit embedded lyrics, including LRC timestamp text. The player shows plain or synced LRC lyrics; tapping a timed line seeks. |
| **Batch tag editor** | Select scanned tracks individually or all/none, apply shared artwork, artist or album serially, and see per-file results. Folder-wide artist/album save and tag whitespace cleanup are also available. |
| **Files** | Pick files and folders through SAF, rename while keeping the extension, tidy names as artist - title, and find byte-identical duplicates with SHA-256. |
| **Edit history** | Summaries of the last 8 successful edits, with private byte backups for files up to 40 MiB and 120 MiB total. Restore needs an existing backup and an accessible document. A separate undo restores the last save. |
| **Local music player** | Media3 playback with queue, seek, shuffle, repeat, background playback through a foreground service, and lock-screen artwork. Favorites and named playlists stay on device. No streaming-service integration. |
| **Playlist sorting** | Insertion order, title, artist, album, newest modification, favorites first, plus automatic artist and folder collections. The sort mode persists. |
| **Liquid UI** | Gesture-driven liquid morph between covers, expandable mini-player, artwork-reactive backdrop and vortex, and the editor album/track carousel. iOS-inspired Compose UI without Apple assets. |
| **Lookup** | Optional MusicBrainz lookup, only when requested. Requires internet. |
| **Offline** | Metadata editing works offline. No login, app backend or ads. |

**Metadata formats:** MP3 · FLAC · M4A/M4B/MP4 · OGG/OGA · Opus · WAV · AIF/AIFF · WMA · DSF

An editable format is not guaranteed to play on every device. Playback depends on the device's Media3/system codecs, and WAV artwork display varies between players.

<a id="how-it-works"></a>
## How it works

```mermaid
flowchart LR
  A["Pick file or folder"] --> B["Read tags, artwork, lyrics"]
  B --> C["Edit, crop cover, batch select"]
  C --> D["Preview changes"]
  D --> E["Write working copy and verify"]
  E --> F["Overwrite source and re-check"]
  F -->|WAV artwork save fails| G["New FLAC, WAV kept"]
  B --> H["Local playback, lyrics, playlists"]
  C --> I["Export and Before/After"]
```

<a id="quickstart"></a>
## Quickstart

**Requirements:** JDK 17 · Android SDK 35 · Gradle wrapper 8.14.3 (included)

```bash
git clone https://github.com/homesweetlove/Music_Magic-.git
cd Music_Magic-
./gradlew :app:assembleDebug
```

Debug APK: `app/build/outputs/apk/debug/`

Or open the repository in Android Studio, sync Gradle and run.

Instrumentation tests need a connected emulator or device:

```bash
./gradlew :app:assembleDebugAndroidTest
./gradlew :app:connectedDebugAndroidTest
```

**Edit in the app**

1. Choose a file or folder and grant access.
2. Open a track and edit tags, artwork and lyrics in **음악 정보 편집**.
3. Preview and save. Use the separate WAV/M4A export for conversion.

Open **뮤직 플레이어** from the drawer to play the selected folder. **모든 곡** (all tracks) lists up to 500 tracks, including nested folders.

<a id="install"></a>
## Install the preview APK

1. On Android 10 or later, download [Music-Magic-debug.apk](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk).
2. Open the downloaded file.
3. If asked, allow installs from that browser, then install.

This is a debug-signed preview, not a Google Play release. Source and public release files can be downloaded without signing in to GitHub.

<a id="safety--limits"></a>
## Safety & limits

**Back up valuable files before first use.**

| | Details |
| :--- | :--- |
| **Overwrite** | A working copy is written and verified before the source is overwritten, then text tags are re-read. Recovery is best effort and does not verify artwork or full audio integrity. |
| **Backup** | Undo of the last save keeps one source backup for the whole app. Edit history separately keeps backups for up to 8 entries under the size limits above. A batch can partially succeed. |
| **Size** | Metadata editing accepts files up to **1 GiB**. |
| **Conversion** | Exports PCM WAV and AAC M4A, and Before/After plays the source against a successful export. Extension-only renames are rejected. MP3 encoding and FLAC export are not supported. |
| **Not upscaling** | There is no DSP/AI upscaling engine. Converting to WAV does not restore lost audio detail. |
| **Duplicates** | SHA-256 compares exact file bytes, not audio similarity. |
| **Access** | Compatibility varies by SAF provider. If folder permission is revoked, choose the folder again. |

<a id="tech-stack"></a>
## Tech Stack

| Area | Technology |
| :--- | :--- |
| Language | Kotlin 2.3.21 |
| UI | Jetpack Compose (BOM 2024.12.01), Material 3, Compose Animation |
| Playback | AndroidX Media3 ExoPlayer & Session 1.5.1, media playback foreground service |
| Metadata | [jaudiotagger-android](https://github.com/Kaned1as/jaudiotagger) 2.3.15, RIFF WAV ID3/APIC reader-writer |
| Files | Storage Access Framework, AndroidX DocumentFile |
| Audio conversion | Android platform decoder/encoder → 16-bit PCM WAV, AAC in M4A |
| Lookup | MusicBrainz web service (optional) |
| Build | Android Gradle Plugin 8.13.2 · Gradle 8.14.3 · JDK 17 · compile/target SDK 35 · min SDK 29 |
| CI | GitHub Actions: `:app:assembleDebug`, API 29·35 emulator instrumentation tests |

<a id="repository-structure"></a>
## Repository Structure

```text
Music_Magic-/
├── .github/workflows/android.yml   # debug APK build + API 29/35 emulator tests
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/musicmagic/app/
│       │   │   ├── MainActivity.kt
│       │   │   ├── AudioMetadata.kt        # tag read/write, verify, undo
│       │   │   ├── ArtworkEditing.kt       # crop, zoom, rotate, PNG/JPEG
│       │   │   ├── EditHistory.kt          # edit journal and backups
│       │   │   ├── WavRiffTags.kt          # RIFF WAV ID3/APIC
│       │   │   ├── WavFlacFallback.kt      # WAV artwork → new FLAC
│       │   │   ├── WavConverter.kt         # PCM WAV export
│       │   │   ├── M4aConverter.kt         # AAC M4A export
│       │   │   ├── MusicBrainzLookup.kt
│       │   │   ├── library/                # scan, sort, favorites, playlists
│       │   │   ├── player/                 # Media3 service, now playing, lyrics
│       │   │   └── ui/                     # editor carousels, cover dialog, batch picker
│       │   └── res/
│       └── androidTest/                    # Compose instrumentation tests
├── docs/
│   ├── DESIGN.md
│   └── music-magic-mark.svg
├── gradle/wrapper/
├── THIRD_PARTY_NOTICES.md
└── README.md
```

## Motion, accessibility & verification

<details>
<summary><strong>Liquid Music UI · Motion & accessibility</strong></summary>

- Editor album/track cards use Compose `HorizontalPager` and springs, with artwork parallax, bounded stretch/scale, glow, and gradients while keeping text contrast.
- Subtle editor blur runs on API 31+. Android 10–11 and low-memory devices use scale/stretch and gradients. The editor carousel does not use RuntimeShader/AGSL.
- Player lens distortion uses AGSL on Android 13+ and falls back to springs and parallax on Android 10–12. The vortex is a time-based effect whose brightness changes with play/pause; it is not synced to the audio spectrum or beat.
- Reduced motion and low-RAM devices get lighter decoration.
- TalkBack announcements, sized touch targets such as previous/next buttons, and light/dark themes.
- Folder, metadata and thumbnail work runs off the UI thread.
- See the design notes in [`docs/DESIGN.md`](docs/DESIGN.md). Motion reference: [Inspora fluid liquid card carousel](https://www.inspora.design/posts/fluid-liquid-card-carousel). The carousel was a motion reference only; no site code or assets were copied.

</details>

<details>
<summary><strong>Development & verification</strong></summary>

| Item | Details |
| :--- | :--- |
| **CI** | Pushes to `main` and pull requests build a debug APK (`music-magic-debug`) and run instrumentation tests on API 29 and 35 emulators. |
| **Workflow** | [Android GitHub Actions](https://github.com/homesweetlove/Music_Magic-/actions/workflows/android.yml) |

Earlier record: at `45e70ff`, 7 tests passed on each of the API 29 and API 35 emulators; the debug APK built at `a1f3409`. Physical-device frame timing, memory, SAF compatibility and third-party WAV artwork display still need checking.

</details>

---

### Third-party notices

Music Magic uses the Android-compatible jaudiotagger fork (LGPL-2.1-or-later).

Attribution: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
