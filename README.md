# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV** y **Windows**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

---

## Descarga rápida — Última versión (`v1.0.6`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.0.6-Android.apk` | 67.89 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.6/Kmaron-v1.0.6-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.0.6-TV.apk` | 67.89 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.6/Kmaron-v1.0.6-TV.apk) |
| **Windows (x64 — Recomendado)** | `Kmaron-v1.0.5-Windows-setup.exe` | 144.82 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.5/Kmaron-v1.0.5-Windows-setup.exe) |
| **Windows (x64 — MSI)** | `Kmaron-v1.0.5-Windows.msi` | 177.42 MB | [Descargar MSI](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.5/Kmaron-v1.0.5-Windows.msi) |

---

## Estructura del repositorio

```text
kmaron-releases/
├── README.md
├── releases/
│   ├── latest.json           # Manifiesto maestro para auto-actualización
│   ├── android/
│   │   ├── latest.json       # Metadatos Android Phone
│   │   └── CHANGELOG.md      # Cambios de Android Phone
│   ├── tv/
│   │   ├── latest.json       # Metadatos Android TV
│   │   └── CHANGELOG.md      # Cambios de Android TV
│   └── windows/
│       ├── latest.json       # Metadatos Windows (EXE y MSI)
│       └── CHANGELOG.md      # Cambios de Windows
└── checksums/
    └── v1.0.5-sha256.txt     # Hashes SHA-256 verificables
```

---

## Novedades de `v1.0.6`

- Portadas reales en todo el catálogo: Más de 17 mil enlaces Tier 1 con su portada y banner propios. Se acabaron las imágenes de relleno.
- Tu cuenta de YouTube Music: El inicio de sesión ahora carga tu foto, tu nombre y tus playlists de verdad.
- Letras que avanzan: Letras sincronizadas, nítidas y sin marco: la línea que suena se ilumina.
- Reproductor de video nuevo: Episodios con miniaturas, ajustes con idioma del audio y opciones en un panel negro lateral.
- Videos sin internet: Tus episodios descargados aparecen en Biblioteca y se reproducen sin conexión.
- Animaciones y gestos: Transiciones nuevas en toda la app y desliza largo para cambiar de pestaña.
- Nueva pantalla de bienvenida y nueva hoja “Tu cuenta”.
- Menús de tres puntos rediseñados en música, video, manga y playlists.
- La búsqueda y las fichas de episodios ya no muestran el fondo de pantalla.
- Botones con esquinas suavizadas y estilo unificado.
- Portadas de playlists descargadas en alta resolución.
- “Continuar leyendo” de manga con proporciones correctas.

---

## Actualización desde versiones anteriores

- **Android / Android TV:** Desde la v1.0.4, la app consulta automáticamente `releases/latest.json` para avisarte de nuevas versiones. También puedes instalar el APK encima de la versión actual y conservar tus datos.
- **Windows:** Para pasar de la v1.0.1 a la v1.0.5, ejecuta `Kmaron-v1.0.5-Windows-setup.exe` (o el `.msi`) encima de la instalación existente. Desde la v1.0.5, Kmaron comprueba si hay actualizaciones al abrirse y ofrece **Buscar actualizaciones** junto a la versión instalada.

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.0.5-sha256.txt`](checksums/v1.0.5-sha256.txt) o valida en PowerShell:

```powershell
Get-FileHash .\Kmaron-v1.0.6-Android.apk -Algorithm SHA256
```
