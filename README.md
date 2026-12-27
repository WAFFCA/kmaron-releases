# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.1.15`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.1.14-Android.apk` | 68.92 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.15/Kmaron-v1.1.14-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.1.14-TV.apk` | 68.92 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.15/Kmaron-v1.1.14-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.1.15-Windows-setup.exe` | 161.90 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.15/Kmaron-v1.1.15-Windows-setup.exe) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.1.15-Linux-amd64.deb` | 228.20 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.15/Kmaron-v1.1.15-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.1.15-Linux-x86_64.AppImage` | 380.65 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.15/Kmaron-v1.1.15-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.1.15](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.1.15)

---

## Novedades de `v1.1.15` — Cambios: comentarios en cada obra, reportes y Video con enlaces elegidos

- Comentarios en cada obra: Video y manga tienen la pestaña «Comentarios»: escribe, responde, da me gusta y di de qué episodio o capítulo hablas. Los spoilers salen tapados hasta que los tocas.
- Video con enlaces elegidos: Video muestra solo obras de los proveedores que Kmaron revisa. Hay menos títulos, pero más anime y películas nuevas, como la saga completa de Harry Potter.
- Reporta lo que no funciona: La bandera de cada ficha avisa si algo no carga, es otra obra, le faltan episodios o el idioma no es el que dice.
- Música y radio: tras horas de uso, las búsquedas y las canciones ya no deberían quedarse sin responder.
- Cerca de 2.800 enlaces nuevos, con el idioma que indica cada página. Se corrigieron los que abrían una obra distinta.
- Las búsquedas de Video ya no pasan por YetiPelis, Gnula, TioAnime, JKAnime ni DoramasFlix. Lo que tenías en «Continuar viendo» se conserva.
- TV en vivo y el apartado +18 siguen igual.
- Títulos con símbolos raros («Locke &amp; Key») ahora se leen bien.
- Kmaron cuenta cuántas personas usan la app y cuánto tiempo, sin nombre ni qué ves. Un aviso lo explica la primera vez y puedes apagarlo en Ajustes.
- Se pueden denunciar comentarios y borrar los propios.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.1.15-Windows-setup.exe`. Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.1.15-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.1.15-Linux-x86_64.AppImage && ./Kmaron-v1.1.15-Linux-x86_64.AppImage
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
    └── v1.1.15-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.1.15-sha256.txt`](checksums/v1.1.15-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.1.14-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.1.15-Linux-amd64.deb
```
