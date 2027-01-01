<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

<img src="docs/music-magic-mark.svg" alt="Music Magic app icon" width="112" />

# Music Magic — Android MP3·FLAC-Tag-Editor & lokaler Musikplayer

**Android-Editor für Audio-Metadaten (ID3-Tags) und lokaler Musikplayer**, entwickelt mit Kotlin und Jetpack Compose.<br />
Bearbeitet Tags, Albumcover und Liedtexte echter Musikdateien wie MP3, FLAC, M4A und WAV und spielt die auf dem Gerät gespeicherte Musik ab.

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

[Direkter APK-Download](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk) · [Release-Hinweise](https://github.com/homesweetlove/Music_Magic-/releases/tag/v1.0.0-liquid-ui)

> **APK-Hinweis:** Das veröffentlichte APK `v1.0.0-liquid-ui` ist die ältere Editor-Vorschau. Der Quellstand von `main` ist **1.2.0** (Liquid Morph, Cover-Editor, hochauflösendes WAV, Wiedergabelisten), und ein APK dieser Version wurde noch nicht als Release veröffentlicht. Bauen Sie 1.2.0 selbst über [Quickstart](#quickstart) weiter unten.

[Funktionen](#features) · [Funktionsweise](#how-it-works) · [Schnellstart](#quickstart) · [Installation](#install) · [Sicherheit](#safety--limits) · [Technik](#tech-stack) · [Struktur](#repository-structure)

</div>

---

<a id="features"></a>
## Funktionen

Music Magic **schreibt Metadaten in die tatsächliche Audiodatei**, statt nur die Anzeige in der App zu ändern. Beim Speichern wird das ausgewählte Quelldokument standardmäßig überschrieben.

| | Funktion |
| :--- | :--- |
| **MP3·FLAC-Tag-Bearbeitung** | Titel, Künstler, Album, Albumkünstler, Genre, Jahr und Titelnummer bearbeiten. Eine reine Cover-Änderung kann gespeichert werden, und ein leerer Titel oder Künstler ist erlaubt. |
| **Albumcover-Editor** | Cover einbetten oder entfernen; quadratischer Mittelzuschnitt, 1–3× Zoom, 90°-Drehung, PNG- oder JPEG-Ausgabe, wobei der tatsächlich kodierte MIME-Typ im Tag gespeichert wird. |
| **WAV-Cover** | Schreibt einen ID3v2.3/APIC-Frontcover-Chunk in gewöhnliches RIFF-WAV, ohne die Samples neu zu kodieren, und liest ihn danach zur Prüfung erneut ein. |
| **Hochauflösendes WAV/FLAC** | Taggt 16/24/32-bit Integer-PCM-WAV ohne Sample-Änderung. Wenn das WAV-Cover nicht gespeichert werden kann, wird mit dem Geräte-FLAC-Encoder eine **neue FLAC-Datei** geschrieben und deren STREAMINFO-Bittiefe geprüft; das ursprüngliche WAV bleibt erhalten. Float-PCM- und Mehrkanalquellen werden nicht automatisch konvertiert. |
| **Liedtexte** | Eingebettete Liedtexte bearbeiten, einschließlich LRC-Zeitstempeltext. Der Player zeigt einfache oder synchronisierte LRC-Texte; ein Tipp auf eine zeitgesteuerte Zeile springt zu dieser Stelle. |
| **Stapel-Tag-Editor** | Gescannte Titel einzeln oder alle/keine auswählen, gemeinsames Cover, Künstler oder Album nacheinander speichern und das Ergebnis je Datei anzeigen. Außerdem speichern von Künstler/Album für einen ganzen Ordner und Bereinigung von Leerzeichen in Tags. |
| **Dateien** | Dateien und Ordner über SAF wählen, umbenennen unter Beibehaltung der Erweiterung, Namen als Künstler - Titel ordnen und byteidentische Duplikate mit SHA-256 finden. |
| **Bearbeitungsverlauf** | Vorher/Nachher-Zusammenfassungen der letzten 8 erfolgreichen Bearbeitungen, mit privaten Byte-Sicherungen für Dateien bis 40 MiB und insgesamt 120 MiB. Eine Wiederherstellung braucht eine vorhandene Sicherung und ein zugängliches Dokument. Ein separates Rückgängig stellt das letzte Speichern wieder her. |
| **Lokaler Musikplayer** | Media3-Wiedergabe mit Warteschlange, Suche, Zufall, Wiederholung, Hintergrundwiedergabe über einen Vordergrunddienst und Cover auf dem Sperrbildschirm. Favoriten und benannte Wiedergabelisten bleiben auf dem Gerät. Keine Anbindung an Streamingdienste. |
| **Sortierung von Wiedergabelisten** | Einfügereihenfolge, Titel, Künstler, Album, neueste Änderung, Favoriten zuerst, plus automatische Sammlungen nach Künstler und Ordner. Der Sortiermodus bleibt erhalten. |
| **Liquid UI** | Gestengesteuertes Liquid Morph zwischen Covern, erweiterbarer Mini-Player, coverfarbener Hintergrund und Vortex sowie das Album-/Titel-Karussell des Editors. iOS-inspirierte Compose-UI ohne Apple-Assets. |
| **Suche** | Optionale MusicBrainz-Suche, nur auf ausdrückliche Anfrage. Internet erforderlich. |
| **Offline** | Die Metadatenbearbeitung funktioniert offline. Keine Anmeldung, kein eigener Server, keine Werbung. |

**Metadatenformate:** MP3 · FLAC · M4A/M4B/MP4 · OGG/OGA · Opus · WAV · AIF/AIFF · WMA · DSF

Ein bearbeitbares Format bedeutet nicht, dass es auf jedem Gerät abgespielt wird. Die Wiedergabe hängt von den Media3-/Systemcodecs des Geräts ab, und die Anzeige von WAV-Covern unterscheidet sich je nach Player.

<a id="how-it-works"></a>
## Funktionsweise

```mermaid
flowchart LR
  A["Datei oder Ordner wählen"] --> B["Tags, Cover, Liedtexte lesen"]
  B --> C["Bearbeiten, Cover zuschneiden, Stapelauswahl"]
  C --> D["Änderungen vorschauen"]
  D --> E["Arbeitskopie schreiben und prüfen"]
  E --> F["Quelle überschreiben und erneut prüfen"]
  F -->|WAV-Cover-Speichern schlägt fehl| G["Neue FLAC, WAV bleibt erhalten"]
  B --> H["Lokale Wiedergabe, Liedtexte, Wiedergabelisten"]
  C --> I["Export und Before/After"]
```

<a id="quickstart"></a>
## Schnellstart

**Voraussetzungen:** JDK 17 · Android SDK 35 · Gradle wrapper 8.14.3 (enthalten)

```bash
git clone https://github.com/homesweetlove/Music_Magic-.git
cd Music_Magic-
./gradlew :app:assembleDebug
```

Debug APK: `app/build/outputs/apk/debug/`

Oder das Repository in Android Studio öffnen, Gradle synchronisieren und starten.

Instrumentierungstests benötigen einen verbundenen Emulator oder ein Gerät:

```bash
./gradlew :app:assembleDebugAndroidTest
./gradlew :app:connectedDebugAndroidTest
```

**In der App bearbeiten**

1. Eine Datei oder einen Ordner wählen und Zugriff gewähren.
2. Einen Titel öffnen und Tags, Cover und Liedtexte unter **음악 정보 편집** bearbeiten.
3. Vorschau anzeigen und speichern. Für die Konvertierung den separaten WAV/M4A-Export verwenden.

**뮤직 플레이어** aus der Seitenleiste öffnen, um den ausgewählten Ordner abzuspielen. **모든 곡** (alle Titel) listet bis zu 500 Titel, einschließlich verschachtelter Ordner.

<a id="install"></a>
## Vorschau-APK installieren

1. Auf Android 10 oder neuer [Music-Magic-debug.apk](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk) herunterladen.
2. Die heruntergeladene Datei öffnen.
3. Falls gefragt, Installationen aus diesem Browser zulassen und dann installieren.

Dies ist eine debug-signierte Vorschau, keine Google-Play-Version. Quellcode und öffentliche Release-Dateien können ohne GitHub-Anmeldung heruntergeladen werden.

<a id="safety--limits"></a>
## Sicherheit & Grenzen

**Sichern Sie wertvolle Dateien vor der ersten Verwendung separat.**

| | Details |
| :--- | :--- |
| **Überschreiben** | Eine Arbeitskopie wird geschrieben und geprüft, bevor die Quelle überschrieben wird; danach werden die Text-Tags erneut gelesen. Die Wiederherstellung erfolgt nach bestem Bemühen und prüft weder Cover noch die vollständige Audiointegrität. |
| **Sicherung** | Das Rückgängigmachen des letzten Speicherns behält eine Quellsicherung für die gesamte App. Der Bearbeitungsverlauf behält separat Sicherungen für bis zu 8 Einträge unter den oben genannten Größenlimits. Ein Stapel kann teilweise erfolgreich sein. |
| **Größe** | Die Metadatenbearbeitung akzeptiert Dateien bis **1 GiB**. |
| **Konvertierung** | Exportiert PCM-WAV und AAC-M4A; Before/After spielt die Quelle gegen einen erfolgreichen Export ab. Speichern, das nur die Erweiterung ändert, wird abgelehnt. MP3-Kodierung und FLAC-Export werden nicht unterstützt. |
| **Kein Upscaling** | Es gibt keine DSP/KI-Upscaling-Engine. Die Konvertierung nach WAV stellt verlorene Audiodetails nicht wieder her. |
| **Duplikate** | SHA-256 vergleicht die exakten Dateibytes, nicht die Audioähnlichkeit. |
| **Zugriff** | Die Kompatibilität hängt vom SAF-Anbieter ab. Wenn die Ordnerberechtigung widerrufen wird, wählen Sie den Ordner erneut. |

<a id="tech-stack"></a>
## Technik

| Bereich | Technologie |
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
## Repository-Struktur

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

## Bewegung, Barrierefreiheit & Prüfung

<details>
<summary><strong>Liquid Music UI · Bewegung & Barrierefreiheit</strong></summary>

- Album-/Titelkarten des Editors verwenden Compose `HorizontalPager` und Springs, mit Cover-Parallaxe, begrenztem stretch/scale, Glow und Verläufen bei erhaltenem Textkontrast.
- Die dezente Unschärfe der Editor-Karten gilt nur unter Android 12 **API 31+**. Android 10–11 und Geräte mit wenig Speicher verwenden scale/stretch und Verläufe. Dieses Editor-Karussell verwendet kein RuntimeShader/AGSL.
- Die Linsenverzerrung des Players verwendet AGSL RuntimeShader unter Android 13+ und fällt unter Android 10–12 auf Springs und Parallaxe zurück. Der Vortex ist ein zeitbasierter Effekt, dessen Helligkeit sich mit Wiedergabe/Pause ändert; er ist nicht mit dem Audiospektrum oder dem Beat synchronisiert.
- Wenn Systemanimationen ausgeschaltet sind oder wenig Speicher vorhanden ist, wird die dekorative Bewegung reduziert.
- TalkBack-Ansagen, ausreichend große Tippflächen wie Vor-/Zurück-Tasten sowie helle und dunkle Designs werden unterstützt.
- Ordner-, Metadaten- und Miniaturarbeit läuft außerhalb des UI-Threads.
- Designdetails stehen in [`docs/DESIGN.md`](docs/DESIGN.md). Bewegungsreferenz: [Inspora fluid liquid card carousel](https://www.inspora.design/posts/fluid-liquid-card-carousel). Es wurden weder Code noch Design-Assets der Website übernommen.

</details>

<details>
<summary><strong>Entwicklung & Prüfung</strong></summary>

| Punkt | Details |
| :--- | :--- |
| **CI** | Pushes auf `main` und Pull Requests bauen ein Debug-APK, laden es als Artifact `music-magic-debug` hoch und führen Instrumentierungstests auf API-29- und API-35-Emulatoren aus. |
| **Workflow** | [Android GitHub Actions](https://github.com/homesweetlove/Music_Magic-/actions/workflows/android.yml) |

Früherer Stand: Bei `45e70ff` bestanden auf den Emulatoren API 29 und API 35 jeweils 7 Tests; das Debug-APK wurde bei `a1f3409` erfolgreich gebaut. GPU-Framezeiten auf echten Geräten, Speicher, SAF-Kompatibilität und die WAV-Cover-Anzeige in anderen Playern müssen noch geprüft werden.

</details>

---

### Hinweise zu Drittanbietern

Music Magic verwendet den Android-kompatiblen jaudiotagger-Fork (LGPL-2.1-or-later).

Namensnennung: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
