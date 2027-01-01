<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

<img src="docs/music-magic-mark.svg" alt="Music Magic app icon" width="112" />

# Music Magic — Android MP3·FLAC 标签编辑器与本地音乐播放器

使用 Kotlin 和 Jetpack Compose 构建的 **Android 音频元数据（ID3 标签）编辑器和本地音乐播放器**。<br />
编辑 MP3·FLAC·M4A·WAV 等真实音乐文件的标签、专辑封面和歌词，并播放设备上的音乐。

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

[直接下载 APK](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk) · [发行说明](https://github.com/homesweetlove/Music_Magic-/releases/tag/v1.0.0-liquid-ui)

> **APK 说明：** 已发布的 `v1.0.0-liquid-ui` APK 是较早的编辑器预览版。`main` 源码为 **1.2.0**（Liquid Morph、封面编辑器、高解析度 WAV、播放列表），该版本的 APK 尚未作为发行版发布。请通过下方的 [Quickstart](#quickstart) 自行构建 1.2.0。

[功能](#features) · [工作原理](#how-it-works) · [快速开始](#quickstart) · [安装](#install) · [安全](#safety--limits) · [技术栈](#tech-stack) · [结构](#repository-structure)

</div>

---

<a id="features"></a>
## 功能

Music Magic 会**把元数据写入实际音频文件**，而不是只改应用内显示。保存时默认覆盖所选的源文档。

| | 功能 |
| :--- | :--- |
| **MP3·FLAC 标签编辑** | 编辑标题、艺术家、专辑、专辑艺术家、流派、年份和曲目编号。仅更改封面也可以保存，标题或艺术家可以留空。 |
| **专辑封面编辑** | 嵌入或删除封面；正方形居中裁剪、1–3× 缩放、90° 旋转、PNG/JPEG 输出，并把实际编码后的 MIME 写入标签。 |
| **WAV 专辑封面** | 向普通 RIFF WAV 写入 ID3v2.3/APIC 正面封面块，不重新编码音频采样。写入后会再次读取以验证。 |
| **高解析度 WAV/FLAC** | 在不改动采样的情况下为 16/24/32-bit 整数 PCM WAV 写入标签。若无法保存 WAV 封面，则用设备 FLAC 编码器生成**新的 FLAC 文件**并检查其 STREAMINFO 位深；原始 WAV 会保留。float PCM 和多声道源不会自动转换。 |
| **歌词** | 编辑内嵌歌词，包括 LRC 时间戳文本。播放器显示普通歌词或同步 LRC；点按带时间信息的行会跳转到对应位置。 |
| **批量标签编辑** | 单独选择已扫描曲目，或全选/全不选，依次保存共用封面、艺术家或专辑，并报告每个文件的结果。也支持按文件夹批量保存艺术家/专辑，以及标签空白规范化。 |
| **文件整理** | 通过 Android SAF 选择文件和文件夹，在保留扩展名的情况下重命名，将文件名整理为 **艺术家 - 标题**，并用 SHA-256 查找字节完全相同的重复文件。 |
| **编辑记录** | 最近 8 次成功编辑的更改前/后摘要。不超过 40 MiB 的文件会保留私有字节备份，备份合计最多 120 MiB。仅当备份存在且文档可访问时才能还原。另有单独的撤销，可恢复上一次保存。 |
| **本地音乐播放器** | 基于 Media3 的播放、队列、定位、随机播放、循环，通过前台服务进行后台播放，以及锁屏封面。收藏和命名播放列表只保存在设备上。不与流媒体服务集成。 |
| **播放列表排序** | 添加顺序、标题、艺术家、专辑、最近修改、收藏优先，以及按艺术家和文件夹自动归类。排序方式会在下次启动时保留。 |
| **Liquid UI** | 播放器中随手势变化的液态变形（专辑封面之间的 Bézier 桥接）、可展开迷你播放器、随封面颜色变化的背景和漩涡，以及编辑器中的专辑/曲目轮播。参考 iOS 风格的 Compose UI，不使用 Apple 素材。 |
| **曲目信息查找** | 仅在用户主动执行时搜索 MusicBrainz。需要互联网。 |
| **离线** | 元数据编辑可离线进行。无登录、无自有服务器、无广告。 |

**元数据格式：** MP3 · FLAC · M4A/M4B/MP4 · OGG/OGA · Opus · WAV · AIF/AIFF · WMA · DSF

可编辑的格式并不保证能在每台设备上播放。播放取决于设备的 Media3/系统编解码器，其他播放器对 WAV 封面的显示也因应用而异。

<a id="how-it-works"></a>
## 工作原理

```mermaid
flowchart LR
  A["选择文件或文件夹"] --> B["读取标签、封面、歌词"]
  B --> C["编辑、裁剪封面、批量选择"]
  C --> D["预览更改"]
  D --> E["写入工作副本并验证"]
  E --> F["覆盖源文件并再次检查"]
  F -->|WAV 封面保存失败| G["新建 FLAC，保留 WAV"]
  B --> H["本地播放、歌词、播放列表"]
  C --> I["导出与 Before/After"]
```

<a id="quickstart"></a>
## 快速开始

**要求：** JDK 17 · Android SDK 35 · Gradle wrapper 8.14.3（已包含在仓库中）

```bash
git clone https://github.com/homesweetlove/Music_Magic-.git
cd Music_Magic-
./gradlew :app:assembleDebug
```

Debug APK: `app/build/outputs/apk/debug/`

也可以在 Android Studio 中打开仓库，完成 Gradle Sync 后运行。

仪器测试需要已连接的模拟器或设备：

```bash
./gradlew :app:assembleDebugAndroidTest
./gradlew :app:connectedDebugAndroidTest
```

**在应用中编辑**

1. 选择文件或文件夹并授予访问权限。
2. 打开曲目，在 **음악 정보 편집** 中编辑标签、封面和歌词。
3. 预览并保存。转换请使用单独的 WAV/M4A 导出。

从抽屉打开 **뮤직 플레이어** 以播放所选文件夹中的曲目。**모든 곡**（全部曲目）最多列出 500 首，包括嵌套文件夹。

<a id="install"></a>
## 安装预览 APK

1. 在 Android 10 或更高版本的设备上下载 [Music-Magic-debug.apk](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk)。
2. 打开下载的文件。
3. 若系统询问，允许从该浏览器安装，然后安装。

这是 debug 签名的预览版，不是 Google Play 发行版。无需登录 GitHub 即可下载源码和公开发布文件。

<a id="safety--limits"></a>
## 安全与限制

**首次写入前，请另行备份重要文件。**

| | 说明 |
| :--- | :--- |
| **覆盖** | 先写入并验证工作副本，再覆盖源文件，然后重新读取文本标签。失败时会尝试恢复，但不保证成功。不会验证封面或完整音频完整性。 |
| **备份** | 用于撤销上一次保存的源文件备份在整个应用中只有一份。编辑记录会按上述大小条件另行保留最多 8 条备份。批量编辑可能只部分成功。 |
| **大小** | 元数据编辑最多接受 **1 GiB** 的文件。 |
| **转换** | 导出 PCM WAV 和 AAC M4A，并用 Before/After 将源文件与成功的导出结果对比播放。仅更改扩展名的保存会被拒绝。不支持 MP3 编码和 FLAC 导出。 |
| **并非升频** | 没有 DSP/AI 升频引擎。转换为 WAV 不会恢复已丢失的音频细节。 |
| **重复文件** | SHA-256 只比较文件字节是否完全相同，不比较音频相似性。 |
| **访问** | 不同设备或云端 SAF 提供方的兼容性不同。若文件夹权限被撤销，需要重新选择该文件夹。 |

<a id="tech-stack"></a>
## 技术栈

| 领域 | 技术 |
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
## 仓库结构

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

## 动效、无障碍与验证

<details>
<summary><strong>Liquid Music UI · 动效与无障碍</strong></summary>

- 编辑器专辑/曲目卡片使用 Compose `HorizontalPager` 和 spring。使用封面视差、受限的 stretch/scale、光晕和渐变，并保持文本对比度。
- 编辑器卡片的轻微模糊仅在 Android 12 **API 31+** 上启用。Android 10–11 和低内存设备使用 scale/stretch 与渐变。该编辑器轮播不使用 RuntimeShader/AGSL。
- 播放器镜头畸变在 Android 13+ 使用 AGSL RuntimeShader，在 Android 10–12 回退为 spring 与视差。漩涡是随播放/暂停改变亮度的基于时间的效果，不同步音频频谱或节拍。
- 关闭系统动画或处于低内存时，装饰动效会减少。
- 支持 TalkBack 提示、上一首/下一首等触控区域，以及浅色/深色主题。
- 文件夹、元数据和缩略图处理在 UI 线程之外进行。
- 设计细节见 [`docs/DESIGN.md`](docs/DESIGN.md)。动效参考：[Inspora fluid liquid card carousel](https://www.inspora.design/posts/fluid-liquid-card-carousel)。未复制该网站的代码或设计素材。

</details>

<details>
<summary><strong>开发与验证</strong></summary>

| 项目 | 说明 |
| :--- | :--- |
| **CI** | 向 `main` 推送以及 pull request 时构建 debug APK，上传为 `music-magic-debug` artifact，并在 API 29·35 模拟器上运行仪器测试。 |
| **工作流** | [Android GitHub Actions](https://github.com/homesweetlove/Music_Magic-/actions/workflows/android.yml) |

既有记录：在 `45e70ff` 上，API 29 与 API 35 模拟器各通过 7 项测试；在 `a1f3409` 上 debug APK 构建成功。真机 GPU 帧时间、内存、SAF 兼容性以及其他播放器的 WAV 封面显示仍需进一步确认。

</details>

---

### 第三方声明

Music Magic 使用兼容 Android 的 jaudiotagger 分支（LGPL-2.1-or-later）。

署名与许可信息：[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
