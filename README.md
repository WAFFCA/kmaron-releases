# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.1.13`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.1.12-Android.apk` | 69.11 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.12/Kmaron-v1.1.12-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.1.12-TV.apk` | 69.11 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.12/Kmaron-v1.1.12-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.1.13-Windows-setup.exe` | 159.93 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.13/Kmaron-v1.1.13-Windows-setup.exe) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.1.13-Linux-amd64.deb` | 62.87 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.13/Kmaron-v1.1.13-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.1.13-Linux-x86_64.AppImage` | 156.63 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.13/Kmaron-v1.1.13-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.1.13](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.1.13)

---

## Novedades de `v1.1.13` — Cambios: ventana flotante con título y Espacio que no enciende la música

- Ventana flotante de Kmaron: Al pulsar P, Kmaron se convierte en una ventana pequeña siempre visible con el título de lo que ves, en vez de «localhost». P la devuelve a su tamaño y «Volver» deja el video en una esquina para seguir usando la app.
- Espacio pausa el video: Con el video achicado, Espacio pausa o sigue el video. Antes encendía tus Me gusta y esa música no se podía pausar sin cerrar la app.
- Las teclas multimedia del teclado controlan el video mientras está abierto.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.1.13-Windows-setup.exe`. Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.1.13-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.1.13-Linux-x86_64.AppImage && ./Kmaron-v1.1.13-Linux-x86_64.AppImage
  ```
  Kmaron para Linux usa `ffmpeg` y `yt-dlp` del sistema (`sudo apt install ffmpeg yt-dlp`).

---

## Actualizaciones automáticas

- **Android / Android TV:** la app consulta `releases/latest.json` al abrirse, al volver a ella y cada 3 horas. Si solo cambió la interfaz, descarga un paquete firmado y se actualiza sola, sin instalar nada. Si hace falta un APK nuevo, lo descarga, lo verifica y en Android 12 o más nuevo se instala sin preguntar (la primera vez el sistema sí pregunta).
- **Windows:** Kmaron consulta `releases/windows/latest.json`, descarga el instalador, lo verifica con SHA-256, lo instala en silencio y se vuelve a abrir.
- **Linux:** el AppImage se reemplaza solo; con el `.deb` el sistema pide la contraseña para instalarlo.
- Las versiones son obligatorias: el aviso solo tiene el botón «Actualizar».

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
    └── v1.1.13-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.1.13-sha256.txt`](checksums/v1.1.13-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.1.12-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.1.13-Linux-amd64.deb
```
