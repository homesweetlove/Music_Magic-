<div align="center">

<img src="docs/music-magic-mark.svg" alt="Music Magic app icon" width="112" />

# Music Magic — Android MP3·FLAC 태그 편집기 & 로컬 음악 플레이어

**Android audio metadata (ID3 tag) editor and local music player** built with Kotlin and Jetpack Compose.<br />
MP3·FLAC·M4A·WAV 등 실제 음악 파일의 태그·앨범 커버·가사를 편집하고, 기기에 있는 음악을 재생합니다.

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

[직접 다운로드 / Direct APK download](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk) · [릴리스 / Release notes](https://github.com/homesweetlove/Music_Magic-/releases/tag/v1.0.0-liquid-ui)

> **APK 안내 / APK note:** 공개된 `v1.0.0-liquid-ui` APK는 이전 편집기 프리뷰입니다. `main` 소스는 **1.2.0**(Liquid Morph, 커버 편집기, 고해상도 WAV, 플레이리스트)이며, 이 버전의 APK는 아직 릴리스로 올라가지 않았습니다. 1.2.0은 아래 [Quickstart](#quickstart)로 직접 빌드하세요.<br />
> The published `v1.0.0-liquid-ui` APK is the older editor preview. `main` is **1.2.0**, which has not been published as a release APK yet; build it from source.

[Features](#features) · [How it works](#how-it-works) · [Quickstart](#quickstart) · [Install](#install) · [Safety](#safety--limits) · [Tech Stack](#tech-stack) · [Structure](#repository-structure)

</div>

---

<a id="features"></a>
## Features

Music Magic writes **metadata into the actual audio file** instead of only changing what the app displays. Saving overwrites the selected source document by default.<br />
앱 안의 표시만 바꾸는 대신 **실제 오디오 파일에 메타데이터를 기록**합니다.

| | 기능 · Feature |
| :--- | :--- |
| **MP3·FLAC 태그 편집 · Tag editing** | 제목, 아티스트, 앨범, 앨범 아티스트, 장르, 연도, 트랙 번호. 표지나 태그 하나만 바뀌어도 저장 가능하며 제목·아티스트는 비워 둘 수 있습니다. / Edit title, artist, album, album artist, genre, year and track number. A cover-only change can be saved, and blank title or artist is allowed. |
| **앨범 커버 · Album art editor** | 커버 삽입·삭제, 정사각 중앙 크롭, 1–3× 줌, 90° 회전, PNG/JPEG 출력. 실제 인코딩된 MIME을 태그에 기록합니다. / Embed or remove artwork; square center crop, 1–3× zoom, 90° rotation, PNG or JPEG output, with the real encoded MIME stored in the tag. |
| **WAV 앨범 커버 · WAV artwork** | 일반 RIFF WAV에 ID3v2.3/APIC 프론트 커버 청크를 기록하며 오디오 샘플은 재인코딩하지 않습니다. 기록 후 다시 읽어 검증합니다. / Writes an ID3v2.3/APIC front-cover chunk into ordinary RIFF WAV without re-encoding samples, then re-reads it to verify. |
| **고해상도 WAV/FLAC · High-res WAV** | 16/24/32-bit 정수 PCM RIFF WAV를 샘플 변경 없이 태깅합니다. WAV 커버 저장이 실패하면 기기 FLAC 인코더로 **새 FLAC 파일**을 만들고 STREAMINFO 비트 깊이를 확인합니다. 원본 WAV는 유지됩니다. float PCM·멀티채널은 자동 변환하지 않습니다. / Tags 16/24/32-bit integer PCM WAV in place. If WAV artwork cannot be saved, a new FLAC is written with the device encoder and its STREAMINFO bit depth is checked; the original WAV is kept. Float PCM and multichannel sources are not auto-converted. |
| **가사 · Lyrics** | 내장 가사 편집(LRC 타임스탬프 텍스트 포함). 플레이어의 가사 보기에서 일반 가사 또는 동기화 LRC를 표시하고, 시간 정보가 있는 줄을 누르면 해당 위치로 이동합니다. / Edit embedded lyrics, including LRC timestamp text. The player shows plain or synced LRC lyrics; tapping a timed line seeks. |
| **일괄 편집 · Batch tag editor** | 스캔한 곡을 개별 선택하거나 전체 선택/해제하고, 공통 커버·아티스트·앨범을 순차 저장한 뒤 파일별 결과를 보고합니다. 폴더 단위 아티스트/앨범 일괄 저장과 태그 공백 정규화도 있습니다. / Select scanned tracks individually or all/none, apply shared artwork, artist or album serially, and see per-file results. Folder-wide artist/album save and tag whitespace cleanup are also available. |
| **파일 정리 · Files** | Android SAF로 파일·폴더 선택, 확장자를 유지한 이름 변경, **아티스트 - 제목** 파일명 정리, SHA-256 바이트 동일 중복 파일 검사. / Pick files and folders through SAF, rename while keeping the extension, tidy names as artist - title, and find byte-identical duplicates with SHA-256. |
| **편집 기록 · Edit history** | 최근 성공한 편집 8건의 변경 전/후 요약. 40 MiB 이하 파일은 비공개 바이트 백업을 두며 백업 합계는 120 MiB까지입니다. 백업이 있고 문서에 접근할 수 있을 때만 복원합니다. 마지막 저장 되돌리기도 별도로 있습니다. / Summaries of the last 8 successful edits, with private byte backups for files up to 40 MiB and 120 MiB total. Restore needs an existing backup and an accessible document. A separate undo restores the last save. |
| **로컬 음악 플레이어 · Local music player** | Media3 기반 재생, 큐·탐색·셔플·반복, 포그라운드 서비스로 백그라운드 재생, 잠금 화면 커버. 즐겨찾기와 이름 있는 플레이리스트는 기기 안에만 저장됩니다. 스트리밍 서비스와는 연동하지 않습니다. / Media3 playback with queue, seek, shuffle, repeat, background playback through a foreground service, and lock-screen artwork. Favorites and named playlists stay on device. No streaming-service integration. |
| **플레이리스트 정렬 · Playlist sorting** | 추가 순서, 제목, 아티스트, 앨범, 최근 수정, 즐겨찾기 우선. 아티스트·폴더별 자동 모음. 정렬 방식은 다음 실행에도 유지됩니다. / Insertion order, title, artist, album, newest modification, favorites first, plus automatic artist and folder collections. The sort mode persists. |
| **Liquid UI** | 플레이어의 제스처 연동 리퀴드 모프(앨범 커버 사이 Bézier 브리지), 확장형 미니 플레이어, 커버 색상 반응 배경과 보텍스, 편집기의 앨범/곡 캐러셀. iOS 스타일을 참고한 Compose UI이며 Apple 에셋은 쓰지 않습니다. / Gesture-driven liquid morph between covers, expandable mini-player, artwork-reactive backdrop and vortex, and the editor album/track carousel. iOS-inspired Compose UI without Apple assets. |
| **곡 정보 검색 · Lookup** | 사용자가 직접 실행할 때만 MusicBrainz 검색. 인터넷 필요. / Optional MusicBrainz lookup, only when requested. Requires internet. |
| **오프라인 · Offline** | 메타데이터 편집은 오프라인. 로그인·자체 서버·광고 없음. / Metadata editing works offline. No login, app backend or ads. |

**지원 형식 / Metadata formats:** MP3 · FLAC · M4A/M4B/MP4 · OGG/OGA · Opus · WAV · AIF/AIFF · WMA · DSF

편집 가능한 형식이 모든 기기에서 재생된다는 뜻은 아닙니다. 재생은 기기의 Media3/시스템 코덱에 따라 달라지고, 다른 플레이어의 WAV 커버 표시도 앱마다 다릅니다.<br />
An editable format is not guaranteed to play on every device. Playback depends on the device's Media3/system codecs, and WAV artwork display varies between players.

<a id="how-it-works"></a>
## How it works

```mermaid
flowchart LR
  A["SAF로 파일·폴더 선택<br/>Pick file or folder"] --> B["태그·커버·가사 읽기<br/>Read tags, artwork, lyrics"]
  B --> C["편집 · 커버 크롭 · 일괄 선택<br/>Edit, crop cover, batch select"]
  C --> D["변경 미리보기<br/>Preview changes"]
  D --> E["작업본 기록 후 검증<br/>Write working copy and verify"]
  E --> F["원본 덮어쓰기 후 재검증<br/>Overwrite source and re-check"]
  F -->|WAV 커버 저장 실패<br/>WAV artwork save fails| G["새 FLAC 파일<br/>New FLAC, WAV kept"]
  B --> H["Media3 로컬 재생<br/>Local playback, lyrics, playlists"]
  C --> I["WAV / AAC M4A 내보내기<br/>Export and Before/After"]
```

<a id="quickstart"></a>
## Quickstart

**요구 사항 / Requirements:** JDK 17 · Android SDK 35 · Gradle wrapper 8.14.3 (저장소에 포함 / included)

```bash
git clone https://github.com/homesweetlove/Music_Magic-.git
cd Music_Magic-
./gradlew :app:assembleDebug
```

Debug APK: `app/build/outputs/apk/debug/`

Android Studio에서 저장소를 열고 Gradle Sync 후 실행해도 됩니다. / Or open the repository in Android Studio, sync Gradle and run.

계측 테스트는 에뮬레이터나 기기가 연결된 상태에서 실행합니다. / Instrumentation tests need a connected emulator or device:

```bash
./gradlew :app:assembleDebugAndroidTest
./gradlew :app:connectedDebugAndroidTest
```

**앱에서 편집하기 / Edit in the app**

1. 파일이나 폴더를 선택하고 접근 권한을 허용합니다. / Choose a file or folder and grant access.
2. 앨범에서 곡을 열고 **음악 정보 편집**에서 태그·커버·가사를 수정합니다. / Open a track and edit tags, artwork and lyrics in **음악 정보 편집**.
3. 변경 내용을 미리 보고 저장합니다. 변환은 별도의 WAV/M4A 내보내기를 사용합니다. / Preview and save. Use the separate WAV/M4A export for conversion.

왼쪽 메뉴의 **뮤직 플레이어**에서 선택한 폴더의 곡을 재생합니다. **모든 곡**은 하위 폴더를 포함해 최대 500곡을 표시합니다.<br />
Open **뮤직 플레이어** from the drawer to play the selected folder. **모든 곡** (all tracks) lists up to 500 tracks, including nested folders.

<a id="install"></a>
## Install the preview APK

1. Android 10 이상 기기에서 [Music-Magic-debug.apk](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk)를 받습니다. / On Android 10 or later, download the APK.
2. 받은 파일을 엽니다. / Open the downloaded file.
3. Android가 요청하면 브라우저의 **알 수 없는 앱 설치**를 허용하고 설치합니다. / If asked, allow installs from that browser, then install.

개발용 서명(debug) 프리뷰이며 Google Play 배포판이 아닙니다. 소스와 공개 릴리스 파일은 GitHub 로그인 없이 받을 수 있습니다.<br />
This is a debug-signed preview, not a Google Play release. Source and public release files can be downloaded without signing in to GitHub.

<a id="safety"></a>
## Safety & limits

**중요한 파일은 처음 쓰기 전에 따로 백업하세요. / Back up valuable files before first use.**

| | 내용 · Details |
| :--- | :--- |
| **원본 덮어쓰기 · Overwrite** | 작업본을 기록·검증한 뒤 원본을 덮어쓰고 텍스트 태그를 다시 확인합니다. 실패 시 복구는 시도하지만 보장하지 않습니다. 커버와 오디오 전체 무결성까지 검증하지는 않습니다. / A working copy is written and verified before the source is overwritten, then text tags are re-read. Recovery is best effort and does not verify artwork or full audio integrity. |
| **백업 · Backup** | 마지막 저장 되돌리기용 원본 백업은 앱 전체에 한 건입니다. 편집 기록은 위 조건의 파일에 대해 최대 8건의 백업을 따로 둡니다. 일괄 편집은 일부만 성공할 수 있습니다. / Undo of the last save keeps one source backup for the whole app. Edit history separately keeps backups for up to 8 entries under the size limits above. A batch can partially succeed. |
| **파일 크기 · Size** | 메타데이터 편집 입력은 최대 **1 GiB**입니다. / Metadata editing accepts files up to **1 GiB**. |
| **변환 · Conversion** | PCM WAV와 AAC M4A로 내보내고, 성공한 결과와 원본을 Before/After로 비교 재생합니다. 확장자만 바꾸는 저장은 막습니다. MP3 인코딩과 FLAC 내보내기는 지원하지 않습니다. / Exports PCM WAV and AAC M4A, and Before/After plays the source against a successful export. Extension-only renames are rejected. MP3 encoding and FLAC export are not supported. |
| **업스케일 아님 · Not upscaling** | DSP/AI 업스케일 엔진은 없습니다. WAV로 바꿔도 손실된 음원 정보는 돌아오지 않습니다. / There is no DSP/AI upscaling engine. Converting to WAV does not restore lost audio detail. |
| **중복 · Duplicates** | SHA-256은 파일 바이트가 완전히 같은지만 비교합니다. / SHA-256 compares exact file bytes, not audio similarity. |
| **접근 · Access** | 기기·클라우드 SAF 제공자마다 호환성이 다릅니다. 폴더 권한이 취소되면 폴더를 다시 선택해야 합니다. / Compatibility varies by SAF provider. If folder permission is revoked, choose the folder again. |

<a id="tech-stack"></a>
## Tech Stack

| 영역 · Area | 사용 기술 · Technology |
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
<summary><strong>Liquid Music UI · 모션과 접근성 / Motion & accessibility</strong></summary>

- 편집기 앨범/곡 카드는 Compose `HorizontalPager`와 spring을 사용합니다. 표지 패럴랙스, 제한된 stretch/scale, 글로우, 그라데이션을 쓰며 텍스트 대비를 유지합니다. / Editor cards use `HorizontalPager` and springs, with artwork parallax and bounded stretch/scale.
- 편집기 카드의 약한 블러는 Android 12 **API 31+**에서만 적용됩니다. Android 10–11과 저메모리 기기는 scale/stretch와 그라데이션을 사용합니다. 이 편집기 캐러셀은 RuntimeShader/AGSL을 쓰지 않습니다. / Subtle editor blur runs on API 31+. The editor carousel does not use RuntimeShader/AGSL.
- 플레이어의 렌즈 왜곡은 Android 13+ AGSL RuntimeShader를 사용하고, Android 10–12는 spring·패럴랙스로 대체합니다. 보텍스는 재생/일시정지에 따라 밝기가 바뀌는 시간 기반 효과이며 오디오 스펙트럼이나 비트에 동기화되지 않습니다. / Player lens distortion uses AGSL on Android 13+ and falls back on Android 10–12. The vortex is time-based, not beat-synced.
- 시스템 애니메이션을 끄거나 저메모리이면 장식 모션이 줄어듭니다. / Reduced motion and low-RAM devices get lighter decoration.
- TalkBack 안내, 이전/다음 버튼 등 터치 영역, 라이트·다크 모드를 지원합니다. / TalkBack announcements, sized touch targets, and light/dark themes.
- 폴더·메타데이터·썸네일 처리는 UI 스레드 밖에서 합니다. / Folder, metadata and thumbnail work runs off the UI thread.
- 디자인 세부 사항은 [`docs/DESIGN.md`](docs/DESIGN.md)를 참고하세요. 모션 참고: [Inspora fluid liquid card carousel](https://www.inspora.design/posts/fluid-liquid-card-carousel). 웹 코드나 디자인 에셋은 가져오지 않았습니다. / See the design notes. The carousel was a motion reference only; no site code or assets were copied.

</details>

<details>
<summary><strong>개발과 검증 / Development & verification</strong></summary>

| 항목 · Item | 내용 · Details |
| :--- | :--- |
| **자동 빌드 · CI** | `main` 푸시와 pull request에서 debug APK를 빌드해 `music-magic-debug` artifact로 올리고, API 29·35 에뮬레이터에서 계측 테스트를 실행합니다. / Pushes to `main` and pull requests build a debug APK (`music-magic-debug`) and run instrumentation tests on API 29 and 35 emulators. |
| **워크플로 · Workflow** | [Android GitHub Actions](https://github.com/homesweetlove/Music_Magic-/actions/workflows/android.yml) |

기존 기록: `45e70ff`에서 API 29·35 에뮬레이터 각 7개 테스트 통과, `a1f3409`에서 debug APK 빌드 성공. 실기기 GPU 프레임 시간, 메모리, SAF 호환성, 다른 플레이어의 WAV 커버 표시는 추가 확인이 필요합니다.<br />
Earlier record: at `45e70ff`, 7 tests passed on each of the API 29 and API 35 emulators; the debug APK built at `a1f3409`. Physical-device frame timing, memory, SAF compatibility and third-party WAV artwork display still need checking.

</details>

---

### Third-party notices

Music Magic은 Android 호환 jaudiotagger 포크(LGPL-2.1-or-later)를 사용합니다. / Music Magic uses the Android-compatible jaudiotagger fork (LGPL-2.1-or-later).

저작권·라이선스 정보 / Attribution: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
