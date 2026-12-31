<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

<img src="docs/music-magic-mark.svg" alt="Music Magic app icon" width="112" />

# Music Magic — Editor de etiquetas MP3·FLAC y reproductor de música local para Android

**Editor de metadatos de audio (etiquetas ID3) y reproductor de música local para Android**, creado con Kotlin y Jetpack Compose.<br />
Edita etiquetas, carátulas y letras de archivos de música reales como MP3, FLAC, M4A y WAV, y reproduce la música almacenada en el dispositivo.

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

[Descarga directa del APK](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk) · [Notas de la versión](https://github.com/homesweetlove/Music_Magic-/releases/tag/v1.0.0-liquid-ui)

> **Nota sobre el APK:** el APK publicado `v1.0.0-liquid-ui` es la vista previa anterior del editor. El código de `main` es **1.2.0** (Liquid Morph, editor de carátulas, WAV de alta resolución, listas de reproducción), y el APK de esta versión aún no se ha publicado como release. Compile 1.2.0 usted mismo desde [Quickstart](#quickstart) más abajo.

[Funciones](#features) · [Cómo funciona](#how-it-works) · [Inicio rápido](#quickstart) · [Instalación](#install) · [Seguridad](#safety--limits) · [Tecnologías](#tech-stack) · [Estructura](#repository-structure)

</div>

---

<a id="features"></a>
## Funciones

Music Magic **escribe los metadatos en el archivo de audio real**, en lugar de cambiar solo lo que muestra la aplicación. Al guardar, se sobrescribe de forma predeterminada el documento de origen seleccionado.

| | Función |
| :--- | :--- |
| **Edición de etiquetas MP3·FLAC** | Edite título, artista, álbum, artista del álbum, género, año y número de pista. Se puede guardar un cambio solo de carátula, y se permite dejar en blanco el título o el artista. |
| **Editor de carátulas** | Inserte o elimine la carátula; recorte cuadrado centrado, zoom 1–3×, rotación de 90°, salida PNG o JPEG, y el MIME realmente codificado se guarda en la etiqueta. |
| **Carátula WAV** | Escribe un bloque de carátula frontal ID3v2.3/APIC en un RIFF WAV ordinario sin recodificar las muestras, y luego lo vuelve a leer para verificarlo. |
| **WAV/FLAC de alta resolución** | Etiqueta WAV PCM entero de 16/24/32-bit sin cambiar las muestras. Si no se puede guardar la carátula WAV, se crea un **archivo FLAC nuevo** con el codificador del dispositivo y se comprueba la profundidad de bits de STREAMINFO; el WAV original se conserva. Las fuentes PCM float y multicanal no se convierten automáticamente. |
| **Letras** | Edite las letras incrustadas, incluido el texto con marcas de tiempo LRC. El reproductor muestra letras simples o LRC sincronizado; al pulsar una línea con tiempo, salta a esa posición. |
| **Editor de etiquetas por lotes** | Seleccione pistas escaneadas de forma individual o todas/ninguna, aplique carátula, artista o álbum compartidos de forma secuencial y vea el resultado por archivo. También hay guardado de artista/álbum por carpeta y limpieza de espacios en las etiquetas. |
| **Archivos** | Elija archivos y carpetas mediante SAF, cambie el nombre conservando la extensión, ordene los nombres como artista - título y encuentre duplicados idénticos byte a byte con SHA-256. |
| **Historial de edición** | Resúmenes de antes/después de las últimas 8 ediciones correctas, con copias de seguridad privadas en bytes para archivos de hasta 40 MiB y 120 MiB en total. La restauración requiere una copia existente y un documento accesible. Hay un deshacer aparte que restaura el último guardado. |
| **Reproductor de música local** | Reproducción con Media3, cola, búsqueda, aleatorio, repetición, reproducción en segundo plano mediante un servicio en primer plano y carátula en la pantalla de bloqueo. Los favoritos y las listas con nombre permanecen en el dispositivo. No hay integración con servicios de streaming. |
| **Orden de listas** | Orden de inserción, título, artista, álbum, modificación más reciente, favoritos primero, además de colecciones automáticas por artista y carpeta. El modo de orden se conserva. |
| **Liquid UI** | Morph líquido controlado por gestos entre carátulas, minirreproductor expandible, fondo y vórtice que reaccionan al color de la carátula, y el carrusel de álbumes/pistas del editor. UI de Compose inspirada en iOS, sin recursos de Apple. |
| **Búsqueda** | Búsqueda opcional en MusicBrainz, solo cuando se solicita. Requiere internet. |
| **Sin conexión** | La edición de metadatos funciona sin conexión. Sin inicio de sesión, servidor propio ni anuncios. |

**Formatos de metadatos:** MP3 · FLAC · M4A/M4B/MP4 · OGG/OGA · Opus · WAV · AIF/AIFF · WMA · DSF

Un formato editable no garantiza que se reproduzca en todos los dispositivos. La reproducción depende de los códecs Media3/del sistema del dispositivo, y la visualización de carátulas WAV varía entre reproductores.

<a id="how-it-works"></a>
## Cómo funciona

```mermaid
flowchart LR
  A["Elegir archivo o carpeta"] --> B["Leer etiquetas, carátula y letras"]
  B --> C["Editar, recortar carátula, selección por lotes"]
  C --> D["Previsualizar cambios"]
  D --> E["Escribir copia de trabajo y verificar"]
  E --> F["Sobrescribir el origen y volver a comprobar"]
  F -->|Falla el guardado de la carátula WAV| G["FLAC nuevo, se conserva el WAV"]
  B --> H["Reproducción local, letras, listas"]
  C --> I["Exportar y Before/After"]
```

<a id="quickstart"></a>
## Inicio rápido

**Requisitos:** JDK 17 · Android SDK 35 · Gradle wrapper 8.14.3 (incluido)

```bash
git clone https://github.com/homesweetlove/Music_Magic-.git
cd Music_Magic-
./gradlew :app:assembleDebug
```

Debug APK: `app/build/outputs/apk/debug/`

También puede abrir el repositorio en Android Studio, sincronizar Gradle y ejecutar.

Las pruebas de instrumentación necesitan un emulador o dispositivo conectado:

```bash
./gradlew :app:assembleDebugAndroidTest
./gradlew :app:connectedDebugAndroidTest
```

**Editar en la aplicación**

1. Elija un archivo o una carpeta y conceda acceso.
2. Abra una pista y edite etiquetas, carátula y letras en **음악 정보 편집**.
3. Previsualice y guarde. Use la exportación WAV/M4A aparte para la conversión.

Abra **뮤직 플레이어** desde el cajón para reproducir la carpeta seleccionada. **모든 곡** (todas las pistas) muestra hasta 500 pistas, incluidas las carpetas anidadas.

<a id="install"></a>
## Instalar el APK de vista previa

1. En Android 10 o posterior, descargue [Music-Magic-debug.apk](https://github.com/homesweetlove/Music_Magic-/releases/download/v1.0.0-liquid-ui/Music-Magic-debug.apk).
2. Abra el archivo descargado.
3. Si se le pide, permita instalaciones desde ese navegador y luego instale.

Esta es una vista previa firmada en modo debug, no una versión de Google Play. El código fuente y los archivos de release públicos se pueden descargar sin iniciar sesión en GitHub.

<a id="safety--limits"></a>
## Seguridad y límites

**Haga una copia de seguridad aparte de los archivos valiosos antes del primer uso.**

| | Detalles |
| :--- | :--- |
| **Sobrescritura** | Se escribe y verifica una copia de trabajo antes de sobrescribir el origen, y luego se vuelven a leer las etiquetas de texto. La recuperación es de mejor esfuerzo y no verifica la carátula ni la integridad completa del audio. |
| **Copia de seguridad** | El deshacer del último guardado conserva una copia del origen para toda la aplicación. El historial de edición conserva por separado copias de hasta 8 entradas según los límites de tamaño anteriores. Un lote puede tener éxito solo en parte. |
| **Tamaño** | La edición de metadatos acepta archivos de hasta **1 GiB**. |
| **Conversión** | Exporta PCM WAV y AAC M4A, y Before/After reproduce el origen frente a una exportación correcta. Se rechazan los guardados que solo cambian la extensión. No se admiten la codificación MP3 ni la exportación FLAC. |
| **No es upscaling** | No hay un motor de upscaling DSP/IA. Convertir a WAV no restaura el detalle de audio perdido. |
| **Duplicados** | SHA-256 compara los bytes exactos del archivo, no la similitud de audio. |
| **Acceso** | La compatibilidad varía según el proveedor SAF. Si se revoca el permiso de la carpeta, vuelva a elegirla. |

<a id="tech-stack"></a>
## Tecnologías

| Área | Tecnología |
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
## Estructura del repositorio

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

## Movimiento, accesibilidad y verificación

<details>
<summary><strong>Liquid Music UI · Movimiento y accesibilidad</strong></summary>

- Las tarjetas de álbum/pista del editor usan `HorizontalPager` de Compose y springs, con paralaje de la carátula, stretch/scale acotados, brillo y degradados, manteniendo el contraste del texto.
- El desenfoque suave de las tarjetas del editor solo se aplica en Android 12 **API 31+**. Android 10–11 y los dispositivos con poca memoria usan scale/stretch y degradados. Este carrusel del editor no usa RuntimeShader/AGSL.
- La distorsión de lente del reproductor usa AGSL RuntimeShader en Android 13+ y recurre a springs y paralaje en Android 10–12. El vórtice es un efecto basado en el tiempo cuyo brillo cambia con reproducción/pausa; no se sincroniza con el espectro de audio ni con el ritmo.
- Si se desactivan las animaciones del sistema o hay poca memoria, el movimiento decorativo se reduce.
- Se admiten anuncios de TalkBack, áreas táctiles como los botones anterior/siguiente, y temas claro/oscuro.
- El trabajo de carpetas, metadatos y miniaturas se ejecuta fuera del hilo de UI.
- Consulte las notas de diseño en [`docs/DESIGN.md`](docs/DESIGN.md). Referencia de movimiento: [Inspora fluid liquid card carousel](https://www.inspora.design/posts/fluid-liquid-card-carousel). No se copió código ni recursos de diseño del sitio.

</details>

<details>
<summary><strong>Desarrollo y verificación</strong></summary>

| Elemento | Detalles |
| :--- | :--- |
| **CI** | Los pushes a `main` y los pull requests compilan un APK debug, lo suben como artifact `music-magic-debug` y ejecutan pruebas de instrumentación en emuladores API 29 y 35. |
| **Flujo de trabajo** | [Android GitHub Actions](https://github.com/homesweetlove/Music_Magic-/actions/workflows/android.yml) |

Registro anterior: en `45e70ff` pasaron 7 pruebas en cada uno de los emuladores API 29 y API 35; el APK debug se compiló en `a1f3409`. El tiempo de fotograma de GPU en dispositivo físico, la memoria, la compatibilidad SAF y la visualización de carátulas WAV en otros reproductores aún deben comprobarse.

</details>

---

### Avisos de terceros

Music Magic usa el fork de jaudiotagger compatible con Android (LGPL-2.1-or-later).

Atribución: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
