# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.0.7`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.0.7-Android.apk` | 67.93 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.7/Kmaron-v1.0.7-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.0.7-TV.apk` | 67.93 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.7/Kmaron-v1.0.7-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.0.7-Windows-setup.exe` | 158.68 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.7/Kmaron-v1.0.7-Windows-setup.exe) |
| **Windows 10/11 (x64 — MSI)** | `Kmaron-v1.0.7-Windows.msi` | 191.01 MB | [Descargar MSI](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.7/Kmaron-v1.0.7-Windows.msi) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.0.7-Linux-amd64.deb` | 61.91 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.7/Kmaron-v1.0.7-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.0.7-Linux-x86_64.AppImage` | 155.67 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.7/Kmaron-v1.0.7-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.0.7](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.0.7)

---

## Novedades de `v1.0.7` — Kmaron en pantalla grande y en tu PC

- La letra, a lo grande: Al abrir una canción entras directo a la letra: líneas grandes en negrita, difuminadas y con desplazamiento suave, sin recuadro. En PC la portada queda a la izquierda y la letra a la derecha; Cola y Ajustes la reemplazan cuando los abres.
- Modo 16:9 rehecho: Al girar el teléfono o en un televisor, Kmaron usa el diseño de Android con riel lateral, reproductor en dos columnas y menús laterales, ahora sin tirones al rotar.
- Cambia el idioma sin salir: En Ajustes del reproductor eliges Latino, Castellano o Subtitulado y el episodio sigue desde el mismo minuto.
- Siguiente capítulo sin conexión: Los episodios descargados ya tienen lista de episodios y pasan solos al siguiente.
- Kmaron para Windows y Linux, nuevo: La PC usa la misma app que Android: música más rápida, letras sincronizadas, video con paneles laterales y manga por géneros.
- Tu cuenta, de verdad: El inicio de sesión espera a leer tu nombre y tu foto antes de cerrarse.
- Televisores: menos desenfoques en vivo y filas fuera de pantalla sin pintar para moverse más fluido con el control.
- PC: reproductor de video propio con pantalla completa real, episodios con portada, saltar intro y siguiente episodio automático.
- PC: barra de música con volumen y posición, atajos de teclado (Espacio, Ctrl+K, Alt+1…5) y Discord en Windows y Linux.
- PC: lector de manga centrado con flechas del teclado y modo pantalla completa.
- Windows: nuevo instalador oscuro con la marca Kmaron; se retiraron el compresor de PDF y las vistas del bot.
- PC: inicia sesión con YouTube Music y ves tu perfil, tus playlists y la sección «Para ti».
- PC: imagen en imagen (PiP) y mini reproductor dentro de la app con la tecla P.
- PC: las descargas de video avanzan de verdad y muestran los MB descargados; ya no se quedan en 0 %.
- PC: elige la carpeta de música y descargas desde Ajustes.
- PC: la actualización automática te muestra las novedades antes de instalar.
- Todas: quita canciones de tus playlists y de las playlists descargadas desde el menú de la canción.
- Android: la notificación de música muestra la portada, también en canciones descargadas.
- Android: la hoja de tu cuenta se desplaza y se cierra deslizando hacia abajo.
- Correcciones: los atajos con Ctrl ya no activan la pantalla completa ni el PiP del video y el volumen ya no se rompe con valores inválidos.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.0.7-Windows-setup.exe` (o el `.msi`). Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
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
    └── v1.0.7-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.0.7-sha256.txt`](checksums/v1.0.7-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.0.7-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.0.7-Linux-amd64.deb
```
