# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.1.6`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.1.6-Android.apk` | 68.09 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.6/Kmaron-v1.1.6-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.1.6-TV.apk` | 69.05 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.6/Kmaron-v1.1.6-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.1.6-Windows-setup.exe` | 159.87 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.6/Kmaron-v1.1.6-Windows-setup.exe) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.1.6-Linux-amd64.deb` | 62.79 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.6/Kmaron-v1.1.6-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.1.6-Linux-x86_64.AppImage` | 156.55 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.6/Kmaron-v1.1.6-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.1.6](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.1.6)

---

## Novedades de `v1.1.6` — Cuenta Kmaron, Kmaroneando y TV en vivo

- Tu cuenta Kmaron en todos tus equipos: Crea tu cuenta con usuario y contraseña. Tus Me gusta, historial, Mi lista, listas y favoritos de manga se sincronizan solos entre teléfono, TV y PC.
- Sigue la música donde la dejaste: Abre la app en otro equipo y toca «Continuar aquí»: la canción sigue en el mismo segundo.
- Kmaroneando y TV en vivo: Nueva sección para escuchar música con amigos al mismo tiempo, con chat. Y los canales en vivo ahora se ven como canales, con los de tu país incluidos.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.1.6-Windows-setup.exe`. Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.1.6-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.1.6-Linux-x86_64.AppImage && ./Kmaron-v1.1.6-Linux-x86_64.AppImage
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
    └── v1.1.6-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.1.6-sha256.txt`](checksums/v1.1.6-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.1.6-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.1.6-Linux-amd64.deb
```
