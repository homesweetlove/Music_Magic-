<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

<img src="docs/music-magic-mark.svg" alt="Music Magic app icon" width="112" />

# Music Magic — Android MP3·FLAC タグエディタ & ローカル音楽プレーヤー

Kotlin と Jetpack Compose で構築した **Android オーディオメタデータ（ID3 タグ）エディタおよびローカル音楽プレーヤー**です。<br />
MP3・FLAC・M4A・WAV など実際の音楽ファイルのタグ・アルバムカバー・歌詞を編集し、端末内の音楽を再生します。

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

[APK を直接ダウンロード](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk) · [リリースノート](https://github.com/homesweetlove/Music_Magic-/releases/tag/v1.0.0-liquid-ui)

> **APK について:** 公開されている `v1.0.0-liquid-ui` APK は以前のエディタプレビューです。`main` のソースは **1.2.0**（Liquid Morph、カバーエディタ、高解像度 WAV、プレイリスト）であり、このバージョンの APK はまだリリースとして公開されていません。1.2.0 は下の [Quickstart](#quickstart) から自分でビルドしてください。

[機能](#features) · [仕組み](#how-it-works) · [クイックスタート](#quickstart) · [インストール](#install) · [安全性](#safety--limits) · [技術スタック](#tech-stack) · [構成](#repository-structure)

</div>

---

<a id="features"></a>
## 機能

Music Magic は、アプリ内の表示だけを変えるのではなく、**実際のオーディオファイルにメタデータを書き込みます**。保存時は、選択した元ドキュメントを既定で上書きします。

| | 機能 |
| :--- | :--- |
| **MP3·FLAC タグ編集** | タイトル、アーティスト、アルバム、アルバムアーティスト、ジャンル、年、トラック番号を編集します。カバーだけの変更でも保存でき、タイトルやアーティストを空欄にできます。 |
| **アルバムカバー編集** | カバーの埋め込み・削除、正方形の中央クロップ、1–3× ズーム、90° 回転、PNG/JPEG 出力。実際にエンコードされた MIME をタグに記録します。 |
| **WAV アルバムカバー** | 通常の RIFF WAV に ID3v2.3/APIC フロントカバーチャンクを書き込み、オーディオサンプルは再エンコードしません。書き込み後に再読み込みして検証します。 |
| **高解像度 WAV/FLAC** | 16/24/32-bit 整数 PCM WAV をサンプル変更なしでタグ付けします。WAV カバーを保存できない場合は、端末の FLAC エンコーダで**新しい FLAC ファイル**を作成し、STREAMINFO のビット深度を確認します。元の WAV は保持されます。float PCM とマルチチャンネル音源は自動変換しません。 |
| **歌詞** | 埋め込み歌詞を編集します（LRC タイムスタンプテキストを含む）。プレーヤーは通常の歌詞または同期 LRC を表示し、時間情報のある行をタップするとその位置へシークします。 |
| **一括タグ編集** | スキャンした曲を個別選択または全選択/全解除し、共通のカバー・アーティスト・アルバムを順次保存して、ファイルごとの結果を報告します。フォルダ単位のアーティスト/アルバム一括保存と、タグ空白の正規化もあります。 |
| **ファイル整理** | Android SAF でファイル・フォルダを選択し、拡張子を保ったまま名前を変更し、**アーティスト - タイトル** 形式に整え、SHA-256 でバイト単位に同一の重複ファイルを検出します。 |
| **編集履歴** | 直近に成功した編集 8 件の変更前/後の要約。40 MiB 以下のファイルは非公開のバイトバックアップを保持し、バックアップ合計は 120 MiB までです。バックアップがあり、ドキュメントにアクセスできる場合のみ復元します。直前の保存を戻す取り消しもあります。 |
| **ローカル音楽プレーヤー** | Media3 による再生、キュー・シーク・シャッフル・リピート、フォアグラウンドサービスによるバックグラウンド再生、ロック画面のカバー。お気に入りと名前付きプレイリストは端末内にのみ保存されます。ストリーミングサービスとは連携しません。 |
| **プレイリスト並び替え** | 追加順、タイトル、アーティスト、アルバム、最近の更新、お気に入り優先。アーティスト・フォルダごとの自動コレクション。並び替え方法は次回起動後も維持されます。 |
| **Liquid UI** | プレーヤーのジェスチャー連動リキッドモーフ（アルバムカバー間の Bézier ブリッジ）、展開可能なミニプレーヤー、カバー色に反応する背景とボルテックス、エディタのアルバム/曲カルーセル。iOS スタイルを参考にした Compose UI で、Apple のアセットは使いません。 |
| **曲情報検索** | ユーザーが明示的に実行したときだけ MusicBrainz を検索します。インターネットが必要です。 |
| **オフライン** | メタデータ編集はオフラインで動作します。ログイン、独自サーバー、広告はありません。 |

**メタデータ形式:** MP3 · FLAC · M4A/M4B/MP4 · OGG/OGA · Opus · WAV · AIF/AIFF · WMA · DSF

編集可能な形式が、すべての端末で再生できることを意味するわけではありません。再生は端末の Media3/システムコーデックに依存し、他のプレーヤーでの WAV カバー表示もアプリごとに異なります。

<a id="how-it-works"></a>
## 仕組み

```mermaid
flowchart LR
  A["ファイルまたはフォルダを選択"] --> B["タグ、カバー、歌詞を読み取り"]
  B --> C["編集、カバーのクロップ、一括選択"]
  C --> D["変更をプレビュー"]
  D --> E["作業コピーを書き込んで検証"]
  E --> F["元ファイルを上書きして再確認"]
  F -->|WAV カバーの保存に失敗| G["新しい FLAC、WAV は保持"]
  B --> H["ローカル再生、歌詞、プレイリスト"]
  C --> I["書き出しと Before/After"]
```

<a id="quickstart"></a>
## クイックスタート

**要件:** JDK 17 · Android SDK 35 · Gradle wrapper 8.14.3（リポジトリに同梱）

```bash
git clone https://github.com/homesweetlove/Music_Magic-.git
cd Music_Magic-
./gradlew :app:assembleDebug
```

Debug APK: `app/build/outputs/apk/debug/`

Android Studio でリポジトリを開き、Gradle Sync のあと実行しても構いません。

計装テストは、エミュレータまたは端末が接続された状態で実行します。

```bash
./gradlew :app:assembleDebugAndroidTest
./gradlew :app:connectedDebugAndroidTest
```

**アプリで編集する**

1. ファイルまたはフォルダを選び、アクセスを許可します。
2. 曲を開き、**음악 정보 편집** でタグ、カバー、歌詞を編集します。
3. 変更をプレビューして保存します。変換には別の WAV/M4A 書き出しを使います。

ドロワーの **뮤직 플레이어** から、選択したフォルダの曲を再生します。**모든 곡**（すべての曲）は、入れ子のフォルダを含めて最大 500 曲を表示します。

<a id="install"></a>
## プレビュー APK のインストール

1. Android 10 以降の端末で [Music-Magic-debug.apk](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk) をダウンロードします。
2. ダウンロードしたファイルを開きます。
3. 求められた場合は、そのブラウザからのインストールを許可してからインストールします。

これは debug 署名のプレビューであり、Google Play の配布版ではありません。ソースと公開リリースファイルは、GitHub にサインインしなくてもダウンロードできます。

<a id="safety--limits"></a>
## 安全性と制限

**大切なファイルは、初めて書き込む前に別途バックアップしてください。**

| | 内容 |
| :--- | :--- |
| **上書き** | 作業コピーを書き込んで検証したあと元ファイルを上書きし、テキストタグを再読み込みします。失敗時の復旧はベストエフォートであり、カバーやオーディオ全体の完全性までは検証しません。 |
| **バックアップ** | 直前の保存を戻すための元ファイルバックアップは、アプリ全体で 1 件です。編集履歴は、上記のサイズ条件を満たすファイルについて最大 8 件のバックアップを別に保持します。一括編集は一部だけ成功することがあります。 |
| **サイズ** | メタデータ編集の入力は最大 **1 GiB** です。 |
| **変換** | PCM WAV と AAC M4A に書き出し、成功した結果と元ファイルを Before/After で比較再生します。拡張子だけを変える保存は拒否します。MP3 エンコードと FLAC 書き出しはサポートしていません。 |
| **アップスケールではない** | DSP/AI アップスケールエンジンはありません。WAV に変換しても、失われた音源情報は戻りません。 |
| **重複** | SHA-256 はファイルのバイトが完全に一致するかだけを比較し、音声の類似性は見ません。 |
| **アクセス** | SAF プロバイダごとに互換性が異なります。フォルダ権限が取り消された場合は、フォルダを再度選択してください。 |

<a id="tech-stack"></a>
## 技術スタック

| 領域 | 技術 |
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
## リポジトリ構成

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

## モーション、アクセシビリティ、検証

<details>
<summary><strong>Liquid Music UI · モーションとアクセシビリティ</strong></summary>

- エディタのアルバム/曲カードは Compose の `HorizontalPager` と spring を使います。カバーのパララックス、制限された stretch/scale、グロー、グラデーションを使い、テキストのコントラストを保ちます。
- エディタカードの弱いブラーは Android 12 の **API 31+** でのみ適用されます。Android 10–11 と低メモリ端末は scale/stretch とグラデーションを使います。このエディタカルーセルは RuntimeShader/AGSL を使いません。
- プレーヤーのレンズ歪みは Android 13+ の AGSL RuntimeShader を使い、Android 10–12 では spring とパララックスにフォールバックします。ボルテックスは再生/一時停止に応じて明るさが変わる時間ベースの効果であり、オーディオスペクトルやビートには同期しません。
- システムのアニメーションをオフにするか低メモリの場合、装飾モーションは軽減されます。
- TalkBack の案内、前へ/次へボタンなどのタッチ領域、ライト/ダークテーマをサポートします。
- フォルダ、メタデータ、サムネイルの処理は UI スレッドの外で行います。
- デザインの詳細は [`docs/DESIGN.md`](docs/DESIGN.md) を参照してください。モーション参考: [Inspora fluid liquid card carousel](https://www.inspora.design/posts/fluid-liquid-card-carousel)。サイトのコードやデザインアセットは取り込んでいません。

</details>

<details>
<summary><strong>開発と検証</strong></summary>

| 項目 | 内容 |
| :--- | :--- |
| **CI** | `main` への push と pull request で debug APK をビルドして `music-magic-debug` artifact として上げ、API 29・35 のエミュレータで計装テストを実行します。 |
| **ワークフロー** | [Android GitHub Actions](https://github.com/homesweetlove/Music_Magic-/actions/workflows/android.yml) |

既存の記録: `45e70ff` で API 29・35 の各エミュレータにおいて 7 件のテストが通過し、`a1f3409` で debug APK のビルドに成功しました。実機の GPU フレーム時間、メモリ、SAF 互換性、他プレーヤーでの WAV カバー表示は、追加確認が必要です。

</details>

---

### サードパーティ通知

Music Magic は Android 互換の jaudiotagger フォーク（LGPL-2.1-or-later）を使用します。

帰属情報: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
