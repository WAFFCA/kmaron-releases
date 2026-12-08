# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.0.8`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.0.8-Android.apk` | 67.98 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.8/Kmaron-v1.0.8-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.0.8-TV.apk` | 67.98 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.8/Kmaron-v1.0.8-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.0.8-Windows-setup.exe` | 158.72 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.8/Kmaron-v1.0.8-Windows-setup.exe) |
| **Windows 10/11 (x64 — MSI)** | `Kmaron-v1.0.8-Windows.msi` | 191.05 MB | [Descargar MSI](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.8/Kmaron-v1.0.8-Windows.msi) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.0.7-Linux-amd64.deb` | 61.91 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.7/Kmaron-v1.0.7-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.0.7-Linux-x86_64.AppImage` | 155.67 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.7/Kmaron-v1.0.7-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.0.8](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.0.8)

---

## Novedades de `v1.0.8` — Actualización de emergencia

- Tus playlists y Me gusta vuelven: Si tu cuenta de YouTube Music mostraba tu foto pero 0 playlists y 0 Me gusta, toca tu foto y luego «Cambiar o reconectar cuenta»: Kmaron repara la sesión solo, sin pedirte la contraseña. Cerrar sesión ya no deja la cuenta a medias.
- Primero la portada: Al abrir una canción en el teléfono ves primero la portada. La letra sigue a un toque, en el botón «Letra».
- Portadas nítidas: Las portadas y tu foto de perfil se cargan en alta resolución: ya no se ven borrosas en pantallas grandes.
- Sin parpadeos en PC: Conectar YouTube Music en Windows ya no hace parpadear la ventana, y el botón «Letra» del reproductor no da destellos.
- Kmaron web: En Ajustes → Acerca de aparece Kmaron web. Todavía no está en línea: pronto podrás crear tu cuenta, obtener Premium y descargar la app desde ahí.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.0.8-Windows-setup.exe` (o el `.msi`). Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.0.7-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.0.7-Linux-x86_64.AppImage && ./Kmaron-v1.0.7-Linux-x86_64.AppImage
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
    └── v1.0.8-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.0.8-sha256.txt`](checksums/v1.0.8-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.0.8-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.0.8-Linux-amd64.deb
```
