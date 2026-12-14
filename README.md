# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.1.4`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.1.4-Android.apk` | 68.04 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.4/Kmaron-v1.1.4-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.1.4-TV.apk` | 68.04 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.4/Kmaron-v1.1.4-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.1.4-Windows-setup.exe` | 159.08 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.4/Kmaron-v1.1.4-Windows-setup.exe) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.1.3-Linux-amd64.deb` | 62.04 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.3/Kmaron-v1.1.3-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.1.3-Linux-x86_64.AppImage` | 155.81 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.3/Kmaron-v1.1.3-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.1.4](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.1.4)

---

## Novedades de `v1.1.4` — Interfaz fiel a los diseños, descargas arregladas y actualizaciones sin bucles

- Hotbar unificado y sin duplicados: Mismo estilo negro opaco en Inicio, Música, Video y Manga, sin botones ni lupas repetidas en Windows.
- Video más rápido y Ficha renovada: Carga al instante, botón de reproducir fijo abajo, título de Temporada arriba de los episodios y 3 puntitos simples junto al título.
- Descargas sin errores y portadas HD: Quitar una descarga ya no duplica ni rompe la reproducción, las portadas antiguas se ven nítidas en HD y la vista de Descargas en Video quedó ordenada.
- Actualizaciones sin bucles: Android y Windows ya no repiten el aviso de actualizar varias veces durante o después de la descarga.
- Manga limpio y Windows pulido: Ocultas las tarjetas sin portada en Manga y restauradas las portadas y botones dentro de las fichas en Windows.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.1.4-Windows-setup.exe`. Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.1.3-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.1.3-Linux-x86_64.AppImage && ./Kmaron-v1.1.3-Linux-x86_64.AppImage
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
    └── v1.1.4-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.1.4-sha256.txt`](checksums/v1.1.4-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.1.4-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.1.4-Linux-amd64.deb
```
