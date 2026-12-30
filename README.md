# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.1.17`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.1.16-Android.apk` | 66.79 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.17/Kmaron-v1.1.16-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.1.16-TV.apk` | 66.79 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.17/Kmaron-v1.1.16-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.1.17-Windows-setup.exe` | 160.60 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.17/Kmaron-v1.1.17-Windows-setup.exe) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.1.17-Linux-amd64.deb` | 226.89 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.17/Kmaron-v1.1.17-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.1.17-Linux-x86_64.AppImage` | 379.34 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.17/Kmaron-v1.1.17-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.1.17](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.1.17)

---

## Novedades de `v1.1.17` — Cambios: Kmaroneando, reproductor de música, subtítulos y cuenta

- Kmaroneando renovado: Sala destacada y filtros, video con la portada limpia, letra dentro de la sala, manga leído en grupo y el chat más grande.
- Reproductor de música: Barra de botones redondos, Ajustes en una ficha, letra que puedes adelantar o atrasar y portadas al agregar a una playlist.
- Video y cuenta: Subtítulos a tu gusto, TV en vivo que se reconecta sola y YouTube Music abierto en tus equipos con tu cuenta Kmaron.
- Video suma casi 1.300 obras: películas, series, animes y doramas.
- Cada obra abre sus propios enlaces: se corrigieron unos 200 que estaban en otra de la misma saga.
- En ⋮ puedes activar «Saltar intro siempre» y «Saltar ending siempre»; vienen apagados.
- Botón «Saltar ending» cuando la obra tiene ese dato.
- Al abrir un capítulo desde la lista de la serie sigue donde lo dejaste.
- En PC las obras verticales muestran al lado la ficha y todos sus episodios.
- Icono de descarga nuevo, con avance real y opción de cancelar o pausar.
- Las canciones muestran sus vistas cuando YouTube las informa.
- La canción que tocas carga antes que la siguiente.
- Kmaroneando: puedes ver videos o audios de Google Drive pegando su enlace.
- Kmaroneando: quien dirige la sala puede dejar volver a alguien que sacó.
- Manga: aviso de capítulos nuevos en lo que sigues.
- Se agregaron los botones contrarios que faltaban: deshacer, detener y volver a permitir.
- Ajustes mejor ordenados, con una pantalla de idioma y región más clara.
- En PC la lupa se ve más limpia y puedes cargar tu propio archivo de subtítulos.
- La barra de música suma aleatorio y repetir.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.1.17-Windows-setup.exe`. Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.1.17-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.1.17-Linux-x86_64.AppImage && ./Kmaron-v1.1.17-Linux-x86_64.AppImage
  ```
  Kmaron para Linux ya incluye todo lo que necesita. El .deb es para Ubuntu 22.04 y Debian 12; en versiones más nuevas usa el AppImage.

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
    └── v1.1.17-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.1.17-sha256.txt`](checksums/v1.1.17-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.1.16-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.1.17-Linux-amd64.deb
```
