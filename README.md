<div align="center">
  <img src="assets/elegant-logo.png" alt="Elegant Linux" width="136" height="136" />
  <h1>Elegant for Linux</h1>
  <p><strong>Reproductor musical audiófilo para Linux Mint Cinnamon (Kotlin Multiplatform / Compose Desktop JVM) con identidad Negro Obsidiana &amp; Dorado Champán, motor InnerTubeX, suite completa ReChord (Vinyl / Picture Disc / Poster), descargas offline y Audio Pipeline en vivo.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Linux%20Mint%20Cinnamon%2022.x%20(amd64)-87CF3E?style=for-the-badge&logo=linuxmint&logoColor=090A0D&labelColor=090A0D" alt="Linux Mint Cinnamon" />
    <img src="https://img.shields.io/badge/Runtime-JVM%2021%20%2F%20Compose%20Desktop-E8C882?style=for-the-badge&logo=kotlin&logoColor=090A0D&labelColor=090A0D" alt="Kotlin Compose Desktop" />
    <img src="https://img.shields.io/badge/Audio-InnerTubeX%20%2B%20PipeWire%20%2F%20PulseAudio-E8C882?style=for-the-badge&labelColor=090A0D" alt="InnerTubeX Audio" />
    <a href="https://github.com/darwinsin822/Elegant/releases/download/v14.0.4/Elegant-v14.0.4.apk">
      <img src="https://img.shields.io/badge/Descargar%20APK%20Android-v14.0.4%20(30.3%20MB)-E8C882?style=for-the-badge&logo=android&logoColor=090A0D&labelColor=090A0D" alt="Descargar Elegant v14.0.4 APK" />
    </a>
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/License-GPL--3.0-E8C882?style=for-the-badge&labelColor=090A0D" alt="GPL-3.0" />
    </a>
  </p>

  <p>
    <a href="https://github.com/darwinsin822/Elegant-Linux/releases/download/v14.0.4-linux/elegant_14.0.4_compacto_amd64.deb"><strong>⬇ Descarga directa Linux (.deb) · elegant_14.0.4_compacto_amd64.deb (149 MB)</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/darwinsin822/Elegant/releases/download/v14.0.4/Elegant-v14.0.4.apk"><strong>⬇ APK Android (v14.0.4 · 30.3 MB)</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/darwinsin822/Elegant/releases/latest"><strong>Ver releases de Android</strong></a>
  </p>
</div>

---

## Capturas en Linux Mint Cinnamon

### Modo Claro — Tocadiscos Vinyl Oro Metálico
![Elegant Linux — Modo Claro con tocadiscos Vinyl dorado metálico, brazo mecánico y controles integrados](assets/screenshots/elegant-linux-light-vinyl.jpg)

### Ajustes de Apariencia — Tema, Matugen y Colores Dinámicos
![Elegant Linux — Panel de Ajustes de Apariencia con selección de tema, Matugen colors y colores de portada](assets/screenshots/elegant-linux-settings.jpg)

---

## Arquitectura del Sistema (Kotlin Multiplatform)

**Elegant for Linux** reutiliza directamente el núcleo **KMP (`:shared`)** de [Elegant (Android)](https://github.com/darwinsin822/Elegant) y el host nativo de escritorio **Compose Desktop JVM (`:desktopApp`)** sin duplicar lógica de streaming, base de datos, cola de reproducción ni DSP/UI de ReChord.

```mermaid
flowchart TB
    subgraph UI["Capa de Presentación — Compose Desktop (JVM 21)"]
        HOME["Home / Biblioteca / Historial / Estadísticas"]
        BAR["Player Bar (ReChord + Download + Controles)"]
        FULL["FullscreenPlayerView (#090A0D)"]
        HOST["DesktopElegantPlayerHost.kt"]
        SKIN["ElegantNowPlayingScreen (Vinyl / Picture Disc / Poster)"]
        STUDIO["ReChordAudioStudioDialog (10 funciones)"]
        PIPE["AudioPipelineDialog (Fidelity Score 0–100)"]
    end

    subgraph CORE["Núcleo Compartido KMP (:shared)"]
        ITX["InnerTubeX Streaming & Extraction"]
        LYRICS["LyricsState (sync 100 ms / WordTimestamp)"]
        DB["Room / SQLite Local Database"]
        BRIDGE["ElegantPlayerBridge.kt (buildElegantPipelineInfo)"]
    end

    subgraph DESKTOP["Servicios Linux Mint Cinnamon (:desktopApp)"]
        DL["DownloadManager (InnerTubeX Offline)"]
        AUDIO["Detect: PipeWire / PulseAudio / ALSA"]
        X11["WM_CLASS=Elegant + .desktop + Tray/MPRIS"]
        PKG["Empaquetado: .deb (jpackage) + AppImage (zstd)"]
    end

    BAR -->|"enterExpanded()"| FULL
    BAR -->|"download(track)"| DL
    FULL --> HOST
    HOST --> SKIN
    SKIN --> STUDIO
    SKIN --> PIPE
    HOST --> BRIDGE
    HOST --> LYRICS
    HOST --> AUDIO
    HOST --> DL
    ITX --> DL
    ITX --> DB
```

### Módulos Gradle (`settings.gradle.kts`)

| Módulo | Rol técnico |
| :--- | :--- |
| `:shared` | Núcleo KMP: cliente **InnerTubeX**, base de datos, cola, radio, letras sincronizadas, y el paquete `com.metrolist.shared.ui.player.rechord`. |
| `:desktopApp` | Aplicación **Compose Desktop (JVM)** para Linux (`packageName = "Elegant"`, `vendor = "DarwinSin"`, `WM_CLASS = "Elegant"`), MPRIS, Discord RPC, *Listen Together*, backup/restore y `DownloadManager`. |
| `:androidApp` | Módulo Android original (preservado con **cero regresiones**). |
| `:listenTogetherProto` | Definiciones Protocol Buffers para sesiones sincronizadas *Listen Together*. |
| `:opusDecoder` | Decodificador nativo Opus (`libopus`). |

---

## Características técnicas implementadas

### 1. Suite ReChord en Escritorio (`DesktopElegantPlayerHost.kt`)
Enlaza `ElegantNowPlayingScreen` en `commonMain` directamente a `PlayerState`, `LyricsState`, `PlayerState.queue` y `DownloadManager` con sincronización cada **100 ms** en reproducción (`450 ms` en pausa):
- **Skins intercambiables:** `DEFAULT`, `VINYL` (activo por defecto en acabado **Oro Metálico**), `PICTURE_DISC` y `POSTER` curvo con letras sincronizadas palabra por palabra (`WordTimestamp`).
- **10 funciones de ReChord Audio Studio (`ReChordAudioStudioDialog`):**
  1. **Vinyl Studio:** RPM (`33⅓` / `45` / `78`), tamaño de etiqueta, intensidad de surcos y reflejo especular.
  2. **Scratch / Pitch Scrubbing:** interacción directa sobre el disco giratorio.
  3. **Audio Path Banner:** detección en tiempo real (`BIT-PERFECT` / `HI-RES DIRECT` / `ORIGINAL QUALITY`).
  4. **Ecualizador gráfico de 12 bandas** con *Preamp*, *Limitador suave* y 8 presets audiófilos.
  5. **ReplayGain & Normalización** (*Off*, *Track*, *Album*, *Smart Auto*).
  6. **Memoria de volumen por salida / DAC** con límite seguro (*Safe Cap %*).
  7. **Monitor de buffer look-ahead** (pista activa + siguiente pista en cola) y estado *Gapless*.
  8. **Lead-In Silence configurable** (`0–500 ms`) y *Sample-Rate Switching*.
  9. **Modo horizontal (Landscape)** y vista en panel lateral dentro del shell de escritorio.
  10. **Bucle A-B interactivo** con limpieza automática al cambiar de pista (`LaunchedEffect(currentTrack?.id)`) preservando EQ/Vinilo/DAC, más temporizador de sesión (*Fade-Out*).

### 2. Audio Pipeline adaptado a Linux (`ElegantPlayerBridge.kt`)
`buildElegantPipelineInfo` fue parametrizado de forma **100% retrocompatible** con Android (defaults `"Android"`, `"c2.android"`, `"This phone"`). En Linux detecta el subsistema de audio activo inspeccionando `XDG_RUNTIME_DIR/pipewire-0` y `PULSE_SERVER` / `XDG_RUNTIME_DIR/pulse/native`:
- **PipeWire (Linux Mint)** / **PulseAudio (Linux Mint)** / **ALSA / Linux Audio**
- Decodificadores reportados: `ffmpeg.linux.{aac,flac,opus}.decoder`
- Rutas diferenciadas para **Radio en vivo (Radio-Browser)**, **Local Storage (FLAC)** y **YouTube Music (InnerTubeX OPUS)**.

### 3. Botón de descarga offline InnerTubeX
Disponible tanto en la **barra inferior (`Player.kt`)** como en **ReChord Now Playing (`ElegantNowPlayingScreen.kt`)** (vertical y horizontal):
- Filtra automáticamente streams no descargables (`!isLiveStream && !isLocal && !isUnavailable`).
- Previene doble clic mientras está en progreso o ya descargada (`enabled = !isTrackDownloaded && !isTrackDownloading`).
- Retroalimentación visual por estado:
  - `NOT_DOWNLOADED` → Dorado Champán (`#E8C882`)
  - `QUEUED` / `DOWNLOADING` → Dorado atenuado (`45%`)
  - `DOWNLOADED` → Check verde (`#69F0AE`)
  - `FAILED` → Rojo coral (`#FF6B6B`, reintentable)

### 4. Identidad Visual Negro Obsidiana & Dorado Champán
- Base de fondo unificada en `FullscreenPlayer.kt` (`#090A0D`).
- `Theme.kt` desactiva el override de `MatugenColors` cuando `brandTheme == BrandTheme.METRO` y fija `seedColor = #E8C882` (eliminando fugas de cian).
- En la configuración de **Apariencia** (ver captura superior) el usuario puede alternar tema oscuro/claro, `Matugen colors` y tintado dinámico por carátula.

### 5. Integración nativa con Linux Mint Cinnamon
- Identidad de ventana X11 (`awt.app.id = "Elegant"` y `XToolkit.awtAppClassName = "Elegant"` en `Main.kt`).
- `desktopApp/build.gradle.kts`: `shortcut = true`, `menuGroup = "AudioVideo"`, `appCategory = "AudioVideo"`.
- Lanzador XDG en [`packaging/linux/elegant.desktop`](packaging/linux/elegant.desktop) (`Exec=/opt/elegant/bin/Elegant %U`, `StartupWMClass=Elegant`, `Icon=elegant`, `Categories=AudioVideo;Audio;Player;`).

---

## Instalación y Artefactos Verificados

### Paquetes compilados (`v14.0.4`, `amd64`)

| Artefacto | Tamaño | SHA-256 |
| :--- | :--- | :--- |
| [`elegant_14.0.4_compacto_amd64.deb`](https://github.com/darwinsin822/Elegant-Linux/releases/download/v14.0.4-linux/elegant_14.0.4_compacto_amd64.deb) | `149 MB` | `ca97209b4696ba37aed37342d5edebf4a8f047c47f96020f991f68a0e724bf12` |
| `Elegant-x86_64.AppImage` (local) | `161 MB` | `3252ba87d51d3d2fbf545e218e536dd793448111be95709e507ecfc4104538aa` |

```bash
# Opción 1 — Instalación en Linux Mint / Ubuntu / Debian (.deb)
sudo dpkg -i elegant_14.0.4_compacto_amd64.deb

# Opción 2 — Ejecución portable (AppImage)
chmod +x Elegant-x86_64.AppImage
./Elegant-x86_64.AppImage
```

> **Nota de integración Cinnamon:** Si el ícono no aparece tras instalar una versión previa del `.deb`, copia el lanzador XDG:
> ```bash
> mkdir -p ~/.local/share/applications ~/.local/share/icons/hicolor/512x512/apps
> cp packaging/linux/elegant.desktop ~/.local/share/applications/elegant.desktop
> cp assets/elegant-logo.png ~/.local/share/icons/hicolor/512x512/apps/elegant.png
> update-desktop-database ~/.local/share/applications
> ```

---

## Compilación desde el código fuente

### Requisitos
- **OS:** Linux x86_64 (probado en **Linux Mint 22.3 Zena / X-Cinnamon**)
- **JDK:** OpenJDK 21+
- **Librerías multimedia del sistema:** `libmpv2`, `gstreamer1.0-plugins-{base,good,bad,ugly}`, `libwebkit2gtk-4.1-0`, `libayatana-appindicator3-1`, `libxapp1`
- **RAM recomendada:** ≥ 8 GiB (el compilador Kotlin K2 sobre `:shared` requiere `-Xmx3072m`)

### Compilar y empaquetar (`.deb` + `AppImage`)

```bash
# Compilar Kotlin Desktop JVM (presupuesto de memoria seguro)
./gradlew :desktopApp:compileKotlinJvm \
  --no-daemon --max-workers=1 \
  -Dorg.gradle.jvmargs="-Xmx3072m -XX:MaxMetaspaceSize=768m" \
  -Dkotlin.daemon.jvmargs="-Xmx3072m"

# Generar paquete instalable .deb
./gradlew :desktopApp:packageDeb -Pmetrolist.debug=false \
  --no-daemon --max-workers=1 \
  -Dorg.gradle.jvmargs="-Xmx3072m -XX:MaxMetaspaceSize=768m" \
  -Dkotlin.daemon.jvmargs="-Xmx3072m"

# Empaquetado dual (.deb + AppImage con verificación SHA-256 de appimagetool)
./scripts/build_elegant_linux.sh
```

---

## Auditoría de Calidad, Seguridad y Endurecimiento

El port fue verificado mediante el ciclo **Atenea 2.0 (PERA + `.specify/`)**, el **Escuadrón Tortugas Ninja** y **APolo**:
- **Verificación de regresiones (Maestro Splinter):** *Aprobado* — cero modificaciones en `:androidApp`, cero credenciales/secretos en el repositorio, y `buildElegantPipelineInfo` / `ElegantNowPlayingScreen` 100% retrocompatibles.
- **Hardening UI/UX y QA (Leonardo + Raphael + APolo):**
  - Eliminación de import sin uso (`MatugenColors`) en `Theme.kt`.
  - Unificación de fondo `#090A0D` en `FullscreenPlayer.kt`.
  - Separación de controles (`Spacer(4.dp)`), filtro `!isLocal && !isUnavailable && !isLiveStream`, prevención de doble clic y estados visuales `QUEUED`/`DOWNLOADING`/`DOWNLOADED`/`FAILED`.
  - Reseteo automático del bucle A-B al cambiar `currentTrack?.id` y guarda `durationMs > 0L` en `automixStatus`.
- **Seguridad en empaquetado (`scripts/build_elegant_linux.sh`):** limpieza determinista de `AppDir`, comprobación de existencia antes de `find` bajo `set -euo pipefail`, y verificación SHA-256 de `appimagetool`.

---

## Créditos y Atribución Completa (GNU GPL-3.0)

**Elegant for Linux** es un trabajo derivado que integra y adapta componentes de los siguientes proyectos de código abierto bajo licencia **GNU GPL-3.0** (véase [NOTICE](NOTICE) y [CHANGELOG.md](CHANGELOG.md) para el detalle completo conforme a las secciones 4 y 5 de GPL-3.0):

| Proyecto | Autor / Titular | Repositorio | Licencia | Qué se reutilizó | Qué se modificó en Elegant for Linux |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Elegant (Android)** | DarwinSin (Darwin Pinargote Franco) | [github.com/darwinsin822/Elegant](https://github.com/darwinsin822/Elegant) | GPL-3.0 | Identidad Negro Obsidiana & Dorado Champán, `assets/elegant-logo.png`, módulo KMP `shared/.../rechord/` y 10 funciones de Audio Studio | Portado y conectado a `:desktopApp` (Linux Mint Cinnamon) mediante `DesktopElegantPlayerHost.kt`, Pipeline Linux, botón de descarga y empaquetado `.deb`/`AppImage` |
| **MetroSpot** | DarwinSin (Darwin Pinargote Franco) | [github.com/darwinsin822/MetroSpot](https://github.com/darwinsin822/MetroSpot) | GPL-3.0 | Base de streaming InnerTubeX, motor offline multi-motor, radio en vivo (Radio-Browser), música local, letras sincronizadas y KMP | Base directa de `Elegant` adaptada al host de escritorio JVM |
| **Metrolist** | Metrolist Project y colaboradores | [github.com/MetrolistGroup/Metrolist](https://github.com/MetrolistGroup/Metrolist) | GPL-3.0 | Arquitectura Kotlin Multiplatform / Compose Desktop (`:desktopApp`), base de datos, cola de reproducción, MPRIS, Discord RPC y *Listen Together* | Rebrand a `Elegant`, integración de ReChord en `FullscreenPlayer.kt` / `Player.kt` y tema visual propio |
| **InnerTune** | Zion Huang (`@z-huang`) y colaboradores | [github.com/z-huang/InnerTune](https://github.com/z-huang/InnerTune) | GPL-3.0 | Antecesor directo en la cadena de derivación de Metrolist (estructura cliente YouTube Music y núcleo InnerTube) | Heredado a través de Metrolist / MetroSpot / Elegant |
| **ReChord** | Marlon (`@dabestakoh`) y colaboradores | [github.com/dabestakoh/ReChord](https://github.com/dabestakoh/ReChord) | GPL-3.0 | Concepto visual e interfaz de reproductor *Vinyl*, *Picture Disc*, *Poster*, Audio Path Banner, Audio Pipeline y funciones audiófilas | Reimplementado en Compose Multiplatform en `shared/.../rechord/` y conectado a `PlayerState` / `LyricsState` en Linux |
| **BitChord** | Kushagra Singh (`@kushagrasinghx`) y colaboradores | [github.com/kushagrasinghx/BitChord](https://github.com/kushagrasinghx/BitChord) | GPL-3.0 | Fundación técnica upstream de ReChord para flujos de reproducción, letras y audio | Referenciado en la cadena de derivación |
| **Mochy Music** | `@realidkroo` | [github.com/realidkroo/Mochy-Music](https://github.com/realidkroo/Mochy-Music) | GPL-3.0 | Concepto visual original de los skins *Vinyl* y *Poster* curvo con letras expresivas | Adaptado a la paleta de Elegant en escritorio |
| **Auris** | `@OreoMuncher45` | [github.com/OreoMuncher45/Auris](https://github.com/OreoMuncher45/Auris) | GPL-3.0 | Concepto e interfaz de *Audio Fidelity UI* y medidor *Fidelity Score* (0–100) | Integrado en `AudioPipelineDialog.kt` con detección `PipeWire / PulseAudio / ALSA` |

---

## Licencia

**Elegant for Linux** se distribuye como software libre bajo la licencia **[GNU General Public License v3.0 (GPL-3.0)](LICENSE)**. El código fuente completo y correspondiente está disponible en este repositorio, preservando todos los avisos de copyright y atribución de sus proyectos de origen.
