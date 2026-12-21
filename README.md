# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.1.11`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.1.10-Android.apk` | 69.09 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.11/Kmaron-v1.1.10-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.1.10-TV.apk` | 69.09 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.11/Kmaron-v1.1.10-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.1.11-Windows-setup.exe` | 159.92 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.11/Kmaron-v1.1.11-Windows-setup.exe) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.1.11-Linux-amd64.deb` | 62.85 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.11/Kmaron-v1.1.11-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.1.11-Linux-x86_64.AppImage` | 156.61 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.11/Kmaron-v1.1.11-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.1.11](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.1.11)

---

## Novedades de `v1.1.11` — Cambios: saltar opening, Ajustes completos en PC, Kmaroneando más estable y Latino primero

- Saltar el opening: En anime aparece «Saltar intro» justo durante el opening y te lleva al final exacto. En las demás series aparece «Saltar 85 s» al empezar el capítulo; si lo usas, Kmaron recuerda dónde termina la intro y en los siguientes capítulos de esa temporada te ofrece el salto exacto.
- Ajustes completos en PC: El botón Ajustes ahora abre los mismos ajustes que en Android: Kmaroneando, recomendaciones, idioma de audio, lector de manga, uso de disco y limpiar caché. Lo propio de PC (ventana, carpeta y formato de música, Discord y atajos) está en la sección Windows o Linux. El uso de disco ya muestra el espacio libre real y cuenta tus canciones descargadas.
- Kmaroneando sin saltos ni pantallas congeladas: Con internet lento el video o la música ya no se queda quieto ni salta a cada rato: Kmaron espera a que cargue y solo corrige cuando de verdad vas atrasado. Los turnos de DJ ya no se pasan en bucle y un usuario expulsado no puede volver a entrar a la misma sala.
- Español Latino primero: Las series y películas que tienen Latino y Castellano ahora muestran los dos y eligen Latino por defecto. El portugués ya no aparece como «español». Si un servidor falla, el de respaldo usa sus propios enlaces y no repite el mismo enlace roto.
- Música en PC más confiable: Si una canción no se puede reproducir, el aviso sale al momento en vez de quedarse 20 segundos cargando. Borrar música descargada vuelve a funcionar, y la radio ya no deja ocultas la barra de progreso y las letras al pasar a otra canción.
- Arreglos generales: «Continuar viendo» recuerda el idioma, el carrusel de Videos avanza solo, Atrás cierra la ventana de Novedades, el temporizador de la radio vuelve a tener 15 minutos y tu sesión de Kmaron ya no se cierra sola al renovarse en dos sitios a la vez. En Linux el bot vuelve a encontrar sus programas.
- Actualizaciones y descargas más seguras: Sin internet, Kmaron ya no se salta durante 6 horas los avisos de actualización obligatoria. El reproductor local solo abre servidores de video públicos.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.1.11-Windows-setup.exe`. Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.1.11-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.1.11-Linux-x86_64.AppImage && ./Kmaron-v1.1.11-Linux-x86_64.AppImage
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
    └── v1.1.11-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.1.11-sha256.txt`](checksums/v1.1.11-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.1.10-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.1.11-Linux-amd64.deb
```
