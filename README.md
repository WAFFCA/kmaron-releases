# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.1.0`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.1.0-Android.apk` | 68.00 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.0/Kmaron-v1.1.0-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.1.0-TV.apk` | 68.00 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.0/Kmaron-v1.1.0-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.1.0-Windows-setup.exe` | 158.61 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.0/Kmaron-v1.1.0-Windows-setup.exe) |
| **Windows 10/11 (x64 — MSI)** | `Kmaron-v1.1.0-Windows.msi` | 191.09 MB | [Descargar MSI](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.0/Kmaron-v1.1.0-Windows.msi) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.1.0-Linux-amd64.deb` | 61.98 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.0/Kmaron-v1.1.0-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.1.0-Linux-x86_64.AppImage` | 155.75 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.0/Kmaron-v1.1.0-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.1.0](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.1.0)

---

## Novedades de `v1.1.0` — Inicio como YouTube Music, red sin cortes y fondos en PC

- «Para ti» completo: Ahora ves todas las secciones de tu inicio de YouTube Music (antes solo 5), y las que YouTube Music carga al bajar. Los artistas salen en círculo y «Selección rápida» aparece en filas, como en la app oficial.
- Edita tu inicio: Al final de «Para ti» toca «Editar inicio» para subir, bajar u ocultar secciones. Kmaron recuerda tu orden.
- Cambiar de datos a wifi ya no corta la música: Al pasar de datos a wifi (o al revés) Kmaron renueva el audio solo y sigue en el mismo segundo. Si te quedas sin internet, la canción se reanuda cuando vuelve la conexión. En Android, Windows y Linux.
- Fondos de pantalla en Windows y Linux: En Ajustes, «Fondo de Kmaron» ahora funciona: abre la galería 4K, elige tu propia foto, GIF o video desde la PC, o quítalo.
- TV y pantallas grandes en proporción: El reproductor y el catálogo crecen con la pantalla: en televisores 1080p ya no se ve diminuto y en 720p la portada no se aplasta. El aviso y «Continuar en YouTube Music» ya no se enciman.
- Barra lateral plegada sin cortes: En Windows, con la barra izquierda comprimida o la ventana pequeña, ya no aparece la franja oscura que cortaba los colores y el fondo.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.1.0-Windows-setup.exe` (o el `.msi`). Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.1.0-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.1.0-Linux-x86_64.AppImage && ./Kmaron-v1.1.0-Linux-x86_64.AppImage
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
    └── v1.1.0-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.1.0-sha256.txt`](checksums/v1.1.0-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.1.0-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.1.0-Linux-amd64.deb
```
