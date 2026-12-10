# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.0.9`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.0.9-Android.apk` | 67.99 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.9/Kmaron-v1.0.9-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.0.9-TV.apk` | 67.99 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.9/Kmaron-v1.0.9-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.0.9-Windows-setup.exe` | 158.58 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.9/Kmaron-v1.0.9-Windows-setup.exe) |
| **Windows 10/11 (x64 — MSI)** | `Kmaron-v1.0.9-Windows.msi` | 191.08 MB | [Descargar MSI](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.9/Kmaron-v1.0.9-Windows.msi) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.0.9-Linux-amd64.deb` | 61.98 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.9/Kmaron-v1.0.9-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.0.9-Linux-x86_64.AppImage` | 155.74 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.9/Kmaron-v1.0.9-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.0.9](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.0.9)

---

## Novedades de `v1.0.9` — Radio inteligente, motor más rápido y vistas renovadas

- Radio que sí se parece: La radio continua usa la radio real de YouTube Music (también en Android) y sigue la misma estación. Tus «Me gusta» ya no se cuelan como si fueran canciones parecidas, y se filtran recopilaciones y mixes de horas.
- Motor de música más rápido: Kmaron reutiliza las conexiones, guarda los enlaces de audio mientras sigan vigentes y descarga por bloques. En Android ya no arranca un proceso extra al abrir la app: menos batería y memoria.
- Sin depender de yt-dlp: En Windows y Linux el motor propio busca, reproduce y descarga. yt-dlp queda solo de respaldo: si no se instala en una PC nueva, la app sigue funcionando.
- Perfil sin parpadeo en PC: Actualizar o reparar tu cuenta de YouTube Music ya no abre y cierra una ventana: solo aparece si Google te pide iniciar sesión.
- Vistas como en las capturas: En el teléfono los álbumes y playlists tienen portada cuadrada, colores de la portada y botones en una fila. La cola ya no tiene recuadros: filas limpias como en Windows.
- Álbumes y playlists nuevos: En PC, Linux y el modo 16:9 de Android las playlists y álbumes tienen portada grande, colores de la portada, botón de reproducir verde y una tabla ordenada con título, álbum y fecha.
- Modo TV como en Windows: Android TV y el modo 16:9 ahora se ven como la versión de Windows: menú lateral, reproductor a dos columnas y cola al lado.
- Cola y ventana pequeña: La lista en cola es más limpia y la ventana comprimida ya no rompe los tamaños del reproductor ni de la barra inferior.
- Mi cuenta sin temblores: El panel de Mi cuenta ya no vibra ni se queda negro.
- Descargas sin duplicados: Descargar o quitar descargas en Android ya no duplica canciones, y la animación del audio en la portada ya no sale doble.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.0.9-Windows-setup.exe` (o el `.msi`). Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.0.9-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.0.9-Linux-x86_64.AppImage && ./Kmaron-v1.0.9-Linux-x86_64.AppImage
  ```
  Kmaron para Linux usa `ffmpeg` y `yt-dlp` del sistema (`sudo apt install ffmpeg yt-dlp`).

---

## Actualizaciones automáticas

- **Android / Android TV:** la app consulta `releases/latest.json` y avisa cuando hay una versión nueva.
- **Windows:** Kmaron consulta `releases/windows/latest.json` al abrirse y ofrece descargar e instalar la nueva versión (el instalador se verifica con SHA-256 antes de abrirse).
- **Linux:** descarga la nueva versión desde esta página; `releases/linux/latest.json` indica siempre la última.

---

## Estructura del repositorio

```text
kmaron-releases/
├── README.md
├── releases/
│   ├── latest.json           # Manifiesto maestro (todas las plataformas)
│   ├── android/              # latest.json + CHANGELOG.md del teléfono
│   ├── tv/                   # latest.json + CHANGELOG.md de Android TV
│   ├── windows/              # latest.json + CHANGELOG.md (EXE y MSI)
│   └── linux/                # latest.json + CHANGELOG.md (.deb y AppImage)
└── checksums/
    └── v1.0.9-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.0.9-sha256.txt`](checksums/v1.0.9-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.0.9-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.0.9-Linux-amd64.deb
```
