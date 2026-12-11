# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.1.1`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.1.1-Android.apk` | 68.01 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.1/Kmaron-v1.1.1-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.1.1-TV.apk` | 68.01 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.1/Kmaron-v1.1.1-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.1.1-Windows-setup.exe` | 158.75 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.1/Kmaron-v1.1.1-Windows-setup.exe) |
| **Windows 10/11 (x64 — MSI)** | `Kmaron-v1.1.1-Windows.msi` | 191.10 MB | [Descargar MSI](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.1/Kmaron-v1.1.1-Windows.msi) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.1.1-Linux-amd64.deb` | 62.02 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.1/Kmaron-v1.1.1-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.1.1-Linux-x86_64.AppImage` | 155.79 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.1/Kmaron-v1.1.1-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.1.1](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.1.1)

---

## Novedades de `v1.1.1` — Actualizaciones automáticas, más fluidez y mejor detalle de video y manga

- Kmaron se actualiza solo: Las nuevas versiones son obligatorias y se instalan casi sin preguntar: en Android las mejoras de la interfaz se descargan solas y en Android 12 o más nuevo el APK se instala sin el cuadro de confirmación (después de esta). En Windows el instalador corre en silencio y Kmaron se vuelve a abrir. Kmaron revisa al abrir, al volver y cada 3 horas.
- Música más fluida en Android: Las canciones sin portada ya no traban la lista ni el reproductor: usan una imagen fija en lugar del camarón animado.
- Cinemaron sin lag al entrar: Los pósters ya no usan desenfoque ni animaciones infinitas en el teléfono y la TV, «Para ti» no se vuelve a dibujar si no cambió y las filas que no ves no se dibujan hasta que bajas.
- Episodios y capítulos rediseñados: Cada episodio o capítulo es una tarjeta con el número, el título completo y la descarga dentro. «Reproducir» o «Leer» va a lo ancho, con dos botones iguales debajo, y todo responde al tocarlo.
- PC: fondos, pantalla completa y cola: «Fondos de pantalla» aparece primero en Ajustes › Apariencia con la galería a la vista. La pantalla completa ahora tapa la barra de tareas. La cola y los botones del reproductor de video están pulidos, y el menú lateral ya responde con una ficha abierta.
- PC: inicio de música como en el teléfono: «Selección rápida» en filas y los subtítulos de cada sección también en Windows y Linux. La foto de perfil y la lupa se mueven juntas al cambiar el tamaño de la ventana.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.1.1-Windows-setup.exe` (o el `.msi`). Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.1.1-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.1.1-Linux-x86_64.AppImage && ./Kmaron-v1.1.1-Linux-x86_64.AppImage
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
    └── v1.1.1-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.1.1-sha256.txt`](checksums/v1.1.1-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.1.1-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.1.1-Linux-amd64.deb
```
