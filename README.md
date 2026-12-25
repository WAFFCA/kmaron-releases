# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV**, **Windows** y **Linux**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

Música, películas, series, anime y manga en un solo lugar, con la misma app en el teléfono, el televisor y la PC.

---

## Descarga rápida — Última versión (`v1.1.14`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.1.13-Android.apk` | 68.98 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.14/Kmaron-v1.1.13-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.1.13-TV.apk` | 68.98 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.14/Kmaron-v1.1.13-TV.apk) |
| **Windows 10/11 (x64 — Recomendado)** | `Kmaron-v1.1.14-Windows-setup.exe` | 163.72 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.14/Kmaron-v1.1.14-Windows-setup.exe) |
| **Linux (Debian / Ubuntu / Mint)** | `Kmaron-v1.1.14-Linux-amd64.deb` | 230.08 MB | [Descargar .deb](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.14/Kmaron-v1.1.14-Linux-amd64.deb) |
| **Linux (cualquier distribución)** | `Kmaron-v1.1.14-Linux-x86_64.AppImage` | 382.55 MB | [Descargar AppImage](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.1.14/Kmaron-v1.1.14-Linux-x86_64.AppImage) |

Todas las descargas: [Releases](https://github.com/WAFFCA/kmaron-releases/releases) · Versión actual: [v1.1.14](https://github.com/WAFFCA/kmaron-releases/releases/tag/v1.1.14)

---

## Novedades de `v1.1.14` — Cambios: Linux con todo incluido, menús del video y Ajustes en una sola pantalla

- Opciones y Ajustes en el video: ⋮ Opciones: llenar pantalla, siguiente episodio automático y ventana flotante. ⚙ Ajustes: idioma, velocidad, calidad, audio, subtítulos y servidor. Lo que eliges se mantiene en el siguiente episodio.
- Linux con todo incluido: El AppImage trae los códecs y las piezas para buscar y descargar. La sesión queda guardada en el llavero del sistema.
- Ajustes en una sola pantalla: Las opciones de Windows y Linux están con las demás, y se quitaron las que no hacían nada. Nuevo botón «Reparar motor».
- Música en Windows y Linux: canciones que a veces daban «El final del audio no está disponible» ya suenan.
- Linux: el AppImage abre sin instalar libfuse2.
- Al cambiar de servidor o de idioma, el video sigue en el mismo minuto.
- Cerrar un video mientras carga lo cancela de verdad.
- La música y el video ya no suenan a la vez.
- Los videos descargados se abren después de reiniciar Kmaron y recuerdan el minuto.
- Las descargas de video hacen cola, se cancelan tocando el botón otra vez y prueban otro servidor si uno falla.
- El formato de descarga elegido (Opus, MP3, M4A o FLAC) ahora se aplica.
- «Limpiar caché» borra solo la caché de Kmaron.
- La X respeta «Minimizar a la bandeja».
- Hay un solo interruptor de +18 y se queda como lo dejas.
- Si una actualización falla, se ve el motivo y un botón para reintentar; con internet lento sigue donde iba.
- En Kmaroneando, un corte corto de internet te devuelve solo a la sala.
- Búsqueda: cada obra sale una vez. Ya no aparecen los episodios sueltos («1x01», «1x11») como si fueran películas.
- Películas que estaban mezcladas en una sola ficha (Shrek, Dune, Misión Imposible…) ahora tienen la suya.
- La búsqueda pone primero el título exacto y quita los resultados que no tienen que ver.
- «Saltar intro» usa los tiempos reales de cada episodio. Si nadie los ha publicado, el botón no sale.
- Un episodio descargado se reproduce desde el archivo. Al tocar el ✓ puedes verlo sin conexión o eliminarlo.
- El logo en movimiento es el mismo en toda la app, y cambia con el que elijas en Ajustes.
- El botón de videoclip sale solo en canciones que tienen video, también en las descargadas.
- El panel de episodios muestra las portadas.
- El videoclip se abre dentro de la app.
- Si falta el archivo de una descarga, se avisa en vez de quedarse cargando.
- Catálogo: unas 350 obras que salían dos veces (Squid Game, Black Clover, Kingdom…) ahora tienen una sola ficha.
- Blue Lock ya no trae capítulos de Naruto, Batman ni Attack on Titan: cerca de 100 enlaces pasaron a su obra.
- Buscar en Video responde mucho más rápido.
- En Mi lista, «Me gusta» ya se abre, y los enlaces que guardas tienen su pestaña «Enlaces».
- Manga: si una fuente no devuelve nada, se avisa en vez de dejar la pantalla en blanco.
- Donde falta una portada sale el logo de Kmaron en movimiento.
- Ajustes › Conectar una TV: da la dirección y el código para ver en la TV o el teléfono los videos de esta PC.
- Vuelven unos 1.300 animes que faltaban en el catálogo.
- Las animaciones del logo Origami, Katana, Swimmer, Vortex y Abyssal ya no dan saltos ni se cortan al repetirse.
- Linux: la pantalla de iniciar sesión se ve entera; antes el logo quedaba cortado arriba.
- Linux: ya no salen líneas cruzadas en los campos y los botones, y los iconos se ven completos.
- Video e Inicio usan menos memoria.
- El destacado de Inicio ocupa todo el ancho y la barra de desplazamiento ya no tapa los textos.
- Dragon Ball Z, GT y Super ya abren su propia serie; antes ponían los capítulos del Dragon Ball original.
- Catálogo: títulos sin «Ver …» delante y menos películas repetidas.
- Todo lo que se agrega se puede quitar: en Mi lista, Viendo y Me gusta (video y manga) cada título tiene una ✕, con «Deshacer».
- Playlists: la misma fila de «Agregar a playlist» quita la canción si ya está, y puedes volver a agregarla. También se les cambia el nombre, igual que a tus listas.
- Biblioteca muestra los artistas que sigues, y en Ajustes puedes volver a permitir una canción marcada «No me interesa».
- Manga: nueva pestaña «Descargas» en Biblioteca. Puedes eliminar de una vez los capítulos de un manga o los episodios de una serie.
- Kmaroneando: el DJ puede sacar a alguien de la sala y quitar canciones de la cola.
- Antes de borrar algo, Kmaron pregunta y espera tu respuesta.
- Manga en Windows y Linux: ya se descargan capítulos para leer sin internet, y puedes poner portada a tus playlists.
- Si entraste como invitado, ya puedes iniciar sesión en Kmaron desde «Tu cuenta» o desde Kmaroneando. Las opciones que necesitan cuenta solo salen con la sesión abierta.

---

## Instalación

- **Android / Android TV:** instala el APK (permite "Instalar apps desconocidas" la primera vez). Puedes instalarlo encima de la versión anterior y conservas tus datos.
- **Windows:** ejecuta `Kmaron-v1.1.14-Windows-setup.exe`. Se instala encima de la versión anterior sin duplicarla y conserva tus playlists, descargas y ajustes.
- **Linux (.deb):**
  ```bash
  sudo apt install ./Kmaron-v1.1.14-Linux-amd64.deb
  ```
- **Linux (AppImage):**
  ```bash
  chmod +x Kmaron-v1.1.14-Linux-x86_64.AppImage && ./Kmaron-v1.1.14-Linux-x86_64.AppImage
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
    └── v1.1.14-sha256.txt     # Hashes SHA-256 verificables
```

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.1.14-sha256.txt`](checksums/v1.1.14-sha256.txt) o valida el archivo descargado:

```powershell
Get-FileHash .\Kmaron-v1.1.13-Android.apk -Algorithm SHA256
```
```bash
sha256sum Kmaron-v1.1.14-Linux-amd64.deb
```
