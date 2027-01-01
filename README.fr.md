<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

<div align="center">

<img src="docs/music-magic-mark.svg" alt="Music Magic app icon" width="112" />

# Music Magic — Éditeur de tags MP3·FLAC et lecteur de musique local pour Android

**Éditeur de métadonnées audio (tags ID3) et lecteur de musique local pour Android**, réalisé avec Kotlin et Jetpack Compose.<br />
Modifie les tags, pochettes et paroles de fichiers musicaux réels tels que MP3, FLAC, M4A et WAV, et lit la musique stockée sur l’appareil.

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

[Téléchargement direct de l’APK](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk) · [Notes de version](https://github.com/homesweetlove/Music_Magic-/releases/tag/v1.0.0-liquid-ui)

> **Note sur l’APK :** l’APK publié `v1.0.0-liquid-ui` est l’ancienne préversion de l’éditeur. Le code de `main` est **1.2.0** (Liquid Morph, éditeur de pochette, WAV haute résolution, listes de lecture), et l’APK de cette version n’a pas encore été publié. Compilez 1.2.0 vous-même via [Quickstart](#quickstart) ci-dessous.

[Fonctionnalités](#features) · [Fonctionnement](#how-it-works) · [Démarrage rapide](#quickstart) · [Installation](#install) · [Sécurité](#safety--limits) · [Technologies](#tech-stack) · [Structure](#repository-structure)

</div>

---

<a id="features"></a>
## Fonctionnalités

Music Magic **écrit les métadonnées dans le fichier audio réel**, au lieu de seulement modifier l’affichage dans l’application. L’enregistrement écrase par défaut le document source sélectionné.

| | Fonctionnalité |
| :--- | :--- |
| **Édition des tags MP3·FLAC** | Modifier le titre, l’artiste, l’album, l’artiste de l’album, le genre, l’année et le numéro de piste. Un changement de pochette seule peut être enregistré, et un titre ou un artiste vide est autorisé. |
| **Éditeur de pochette** | Intégrer ou supprimer la pochette ; recadrage carré centré, zoom 1–3×, rotation de 90°, sortie PNG ou JPEG, avec le MIME réellement encodé enregistré dans le tag. |
| **Pochette WAV** | Écrit un chunk de pochette avant ID3v2.3/APIC dans un RIFF WAV ordinaire sans réencoder les échantillons, puis le relit pour vérifier. |
| **WAV/FLAC haute résolution** | Tagge un WAV PCM entier 16/24/32-bit sans modifier les échantillons. Si la pochette WAV ne peut pas être enregistrée, un **nouveau fichier FLAC** est écrit avec l’encodeur de l’appareil et la profondeur de bits STREAMINFO est vérifiée ; le WAV d’origine est conservé. Les sources PCM float et multicanal ne sont pas converties automatiquement. |
| **Paroles** | Modifier les paroles intégrées, y compris le texte horodaté LRC. Le lecteur affiche des paroles simples ou LRC synchronisées ; un appui sur une ligne horodatée se place à cet endroit. |
| **Éditeur de tags par lot** | Sélectionner les pistes scannées une par une ou toutes/aucune, appliquer une pochette, un artiste ou un album communs de façon séquentielle, et voir le résultat par fichier. L’enregistrement artiste/album pour tout un dossier et le nettoyage des espaces dans les tags sont aussi disponibles. |
| **Fichiers** | Choisir des fichiers et dossiers via SAF, renommer en conservant l’extension, ranger les noms en artiste - titre, et trouver les doublons identiques octet par octet avec SHA-256. |
| **Historique d’édition** | Résumés avant/après des 8 dernières éditions réussies, avec des sauvegardes privées en octets pour les fichiers jusqu’à 40 MiB et 120 MiB au total. La restauration nécessite une sauvegarde existante et un document accessible. Une annulation distincte restaure le dernier enregistrement. |
| **Lecteur de musique local** | Lecture Media3 avec file, déplacement, lecture aléatoire, répétition, lecture en arrière-plan via un service de premier plan, et pochette sur l’écran de verrouillage. Les favoris et les listes nommées restent sur l’appareil. Aucune intégration avec des services de streaming. |
| **Tri des listes** | Ordre d’ajout, titre, artiste, album, modification la plus récente, favoris d’abord, plus des collections automatiques par artiste et par dossier. Le mode de tri est conservé. |
| **Liquid UI** | Morph liquide piloté par geste entre les pochettes, mini-lecteur extensible, fond et vortex réactifs à la couleur de la pochette, et carrousel albums/pistes de l’éditeur. UI Compose inspirée d’iOS, sans ressources Apple. |
| **Recherche** | Recherche MusicBrainz facultative, uniquement à la demande. Nécessite Internet. |
| **Hors ligne** | L’édition des métadonnées fonctionne hors ligne. Pas de connexion, de serveur propre ni de publicité. |

**Formats de métadonnées :** MP3 · FLAC · M4A/M4B/MP4 · OGG/OGA · Opus · WAV · AIF/AIFF · WMA · DSF

Un format modifiable n’est pas garanti de se lire sur tous les appareils. La lecture dépend des codecs Media3/système de l’appareil, et l’affichage des pochettes WAV varie selon les lecteurs.

<a id="how-it-works"></a>
## Fonctionnement

```mermaid
flowchart LR
  A["Choisir un fichier ou un dossier"] --> B["Lire tags, pochette, paroles"]
  B --> C["Modifier, recadrer la pochette, sélection par lot"]
  C --> D["Prévisualiser les changements"]
  D --> E["Écrire la copie de travail et vérifier"]
  E --> F["Écraser la source et revérifier"]
  F -->|Échec de l’enregistrement de la pochette WAV| G["Nouveau FLAC, WAV conservé"]
  B --> H["Lecture locale, paroles, listes"]
  C --> I["Export et Before/After"]
```

<a id="quickstart"></a>
## Démarrage rapide

**Prérequis :** JDK 17 · Android SDK 35 · Gradle wrapper 8.14.3 (inclus)

```bash
git clone https://github.com/homesweetlove/Music_Magic-.git
cd Music_Magic-
./gradlew :app:assembleDebug
```

Debug APK: `app/build/outputs/apk/debug/`

Vous pouvez aussi ouvrir le dépôt dans Android Studio, synchroniser Gradle et lancer l’application.

Les tests d’instrumentation nécessitent un émulateur ou un appareil connecté :

```bash
./gradlew :app:assembleDebugAndroidTest
./gradlew :app:connectedDebugAndroidTest
```

**Modifier dans l’application**

1. Choisir un fichier ou un dossier et accorder l’accès.
2. Ouvrir une piste et modifier tags, pochette et paroles dans **음악 정보 편집**.
3. Prévisualiser et enregistrer. Utiliser l’export WAV/M4A distinct pour la conversion.

Ouvrir **뮤직 플레이어** depuis le tiroir pour lire le dossier sélectionné. **모든 곡** (toutes les pistes) liste jusqu’à 500 pistes, y compris les dossiers imbriqués.

<a id="install"></a>
## Installer l’APK de préversion

1. Sur Android 10 ou version ultérieure, télécharger [Music-Magic-debug.apk](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk).
2. Ouvrir le fichier téléchargé.
3. Si demandé, autoriser les installations depuis ce navigateur, puis installer.

Il s’agit d’une préversion signée en debug, pas d’une version Google Play. Le code source et les fichiers de release publics peuvent être téléchargés sans se connecter à GitHub.

<a id="safety--limits"></a>
## Sécurité et limites

**Sauvegardez séparément les fichiers importants avant la première utilisation.**

| | Détails |
| :--- | :--- |
| **Écrasement** | Une copie de travail est écrite et vérifiée avant d’écraser la source, puis les tags texte sont relus. La récupération est au mieux et ne vérifie ni la pochette ni l’intégrité audio complète. |
| **Sauvegarde** | L’annulation du dernier enregistrement conserve une sauvegarde de la source pour toute l’application. L’historique d’édition conserve séparément des sauvegardes pour jusqu’à 8 entrées selon les limites de taille ci-dessus. Un lot peut réussir seulement en partie. |
| **Taille** | L’édition des métadonnées accepte des fichiers jusqu’à **1 GiB**. |
| **Conversion** | Exporte PCM WAV et AAC M4A, et Before/After lit la source face à un export réussi. Les enregistrements qui ne changent que l’extension sont refusés. L’encodage MP3 et l’export FLAC ne sont pas pris en charge. |
| **Pas d’upscaling** | Il n’y a pas de moteur d’upscaling DSP/IA. Convertir en WAV ne restaure pas le détail audio perdu. |
| **Doublons** | SHA-256 compare les octets exacts du fichier, pas la similarité audio. |
| **Accès** | La compatibilité varie selon le fournisseur SAF. Si l’autorisation du dossier est révoquée, choisissez à nouveau le dossier. |

<a id="tech-stack"></a>
## Technologies

| Domaine | Technologie |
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
## Structure du dépôt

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

## Mouvement, accessibilité et vérification

<details>
<summary><strong>Liquid Music UI · Mouvement et accessibilité</strong></summary>

- Les cartes album/piste de l’éditeur utilisent `HorizontalPager` de Compose et des springs, avec parallaxe de la pochette, stretch/scale bornés, halo et dégradés, tout en conservant le contraste du texte.
- Le flou léger des cartes de l’éditeur ne s’applique que sous Android 12 **API 31+**. Android 10–11 et les appareils à faible mémoire utilisent scale/stretch et des dégradés. Ce carrousel d’éditeur n’utilise pas RuntimeShader/AGSL.
- La distorsion de lentille du lecteur utilise AGSL RuntimeShader sous Android 13+ et se rabat sur springs et parallaxe sous Android 10–12. Le vortex est un effet temporel dont la luminosité change selon lecture/pause ; il n’est pas synchronisé au spectre audio ni au rythme.
- Si les animations système sont désactivées ou si la mémoire est faible, le mouvement décoratif est réduit.
- Les annonces TalkBack, les zones tactiles comme les boutons précédent/suivant, et les thèmes clair/sombre sont pris en charge.
- Le traitement des dossiers, métadonnées et miniatures s’exécute hors du thread UI.
- Voir les notes de conception dans [`docs/DESIGN.md`](docs/DESIGN.md). Référence de mouvement : [Inspora fluid liquid card carousel](https://www.inspora.design/posts/fluid-liquid-card-carousel). Aucun code ni ressource de design du site n’a été copié.

</details>

<details>
<summary><strong>Développement et vérification</strong></summary>

| Élément | Détails |
| :--- | :--- |
| **CI** | Les pushes vers `main` et les pull requests compilent un APK debug, le publient comme artifact `music-magic-debug`, et exécutent les tests d’instrumentation sur des émulateurs API 29 et 35. |
| **Workflow** | [Android GitHub Actions](https://github.com/homesweetlove/Music_Magic-/actions/workflows/android.yml) |

Historique antérieur : à `45e70ff`, 7 tests ont réussi sur chacun des émulateurs API 29 et API 35 ; l’APK debug a été compilé à `a1f3409`. Le temps de trame GPU sur appareil physique, la mémoire, la compatibilité SAF et l’affichage des pochettes WAV dans d’autres lecteurs restent à vérifier.

</details>

---

### Mentions relatives aux tiers

Music Magic utilise le fork jaudiotagger compatible Android (LGPL-2.1-or-later).

Attribution : [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
