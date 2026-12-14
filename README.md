# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.1.3`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.1.3-Android.apk` | 68.04 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.3/Kmaron-v1.1.3-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.1.3-TV.apk` | 68.04 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.3/Kmaron-v1.1.3-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.1.3-Windows-setup.exe` | 159.08 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.3/Kmaron-v1.1.3-Windows-setup.exe) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.1.3-Linux-amd64.deb` | 62.04 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.3/Kmaron-v1.1.3-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.1.3-Linux-x86_64.AppImage` | 155.81 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.3/Kmaron-v1.1.3-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.1.3](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.1.3)

---

## Novedades de `v1.1.3` — Nuevo Inicio, Video y Manga renovados

- Nuevo Inicio: Una portada destacada que cambia sola y filas de películas, series, anime y doramas, más lo que estabas viendo y leyendo.
- Video renovado: Portada grande, entra sin trabas y la búsqueda muestra portadas mientras escribes. Se quitaron los «Clásicos».
- Manga más bonito: Portada destacada arriba y búsqueda con portadas.
- Barra y biblioteca por sección: Música, Video y Manga tienen su propia barra y su biblioteca. Crea tus listas, como «Quiero ver» o «Para el finde».
- Windows: música sin saltos: La canción ya no vuelve atrás a los pocos segundos y el título largo se desliza despacio, solo el texto.
- Acerca de ordenado: Botones del mismo tamaño y enlaces claros a la web y a Donar.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.1.3-Windows-setup.exe`. Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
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
    └── v1.1.3-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.1.3-sha256.txt`](checksums/v1.1.3-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.1.3-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.1.3-Linux-amd64.deb
```
