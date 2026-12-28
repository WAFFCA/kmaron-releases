# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.1.16`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.1.15-Android.apk` | 66.25 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.16/Kmaron-v1.1.15-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.1.15-TV.apk` | 66.25 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.16/Kmaron-v1.1.15-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.1.16-Windows-setup.exe` | 159.71 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.16/Kmaron-v1.1.16-Windows-setup.exe) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.1.16-Linux-amd64.deb` | 225.94 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.16/Kmaron-v1.1.16-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.1.16-Linux-x86_64.AppImage` | 378.39 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.16/Kmaron-v1.1.16-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.1.16](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.1.16)

---

## Novedades de `v1.1.16` — Cambios: TV en vivo, Mi lista y Descargas nuevas, y portadas que cargan rápido

- TV en vivo renovada: Más de 1.200 canales abiertos por tema y país, con destacados y los que viste hace poco. Los que no emitían se quitaron.
- Mi lista y Descargas: Tus listas muestran sus portadas, «Viendo» enseña cuántos minutos te quedan y Descargas dice cuánto espacio usas.
- Portadas que cargan rápido: Las portadas pesan mucho menos y ya no dejan tarjetas vacías. Se arreglaron unas 1.600 que faltaban o estaban mal.
- Las caricaturas vuelven a abrir: Rick y Morty, Vaca y Pollito, Johnny Bravo, Los Simpson y otras usan enlaces revisados antes que cualquier otro sitio.
- Puedes buscar en español: «Vaca y Pollito» o «Padre de Familia» ya salen, con o sin tildes.
- Video tiene más filas para explorar, «Ver todo» y una ficha más clara.
- Música: «Ver todo» en las filas de Inicio.
- Los títulos largos se deslizan para leerse enteros, y en computadora las filas tienen flechas.
- Inicio ya no muestra el título de una película sobre la imagen de otra.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.1.16-Windows-setup.exe`. Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.1.16-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.1.16-Linux-x86_64.AppImage && ./Kmaron-v1.1.16-Linux-x86_64.AppImage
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
    └── v1.1.16-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.1.16-sha256.txt`](checksums/v1.1.16-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.1.15-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.1.16-Linux-amd64.deb
```
