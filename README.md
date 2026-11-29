# Kmaron — Releases Oficiales

> Repositorio público oficial de distribución y auto-actualización de **Kmaron** para **Android**, **Android TV** y **Windows**.
> *(Solo contiene binarios firmados, manifiestos de actualización y checksums SHA-256.)*

---

## Descarga rápida — Última versión (`v1.0.4`)

| Plataforma | Archivo | Tamaño | Descarga |
| :--- | :--- | :---: | :---: |
| **Android (Teléfono / Tablet)** | `Kmaron-v1.0.4-Android.apk` | 65.94 MB | [Descargar APK](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.4/Kmaron-v1.0.4-Android.apk) |
| **Android TV / Google TV** | `Kmaron-v1.0.4-TV.apk` | 65.94 MB | [Descargar APK TV](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.4/Kmaron-v1.0.4-TV.apk) |
| **Windows (x64 — Recomendado)** | `Kmaron-v1.0.1-Windows-setup.exe` | 142.48 MB | [Descargar EXE](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.1/Kmaron-v1.0.1-Windows-setup.exe) |
| **Windows (x64 — MSI)** | `Kmaron-v1.0.1-Windows.msi` | 174.36 MB | [Descargar MSI](https://github.com/WAFFCA/kmaron-releases/releases/download/v1.0.1/Kmaron-v1.0.1-Windows.msi) |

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
    └── v1.0.4-sha256.txt     # Hashes SHA-256 verificables
```

---

## Novedades de `v1.0.4`

- Catálogo separado estrictamente en Películas, Series, Anime y Doramas (5,592 enlaces enriquecidos con 99.45% de portadas y banners 16:9).
- Corrección de colisiones en Música ("Tu espacio musical" / "Seguir escuchando") y en "Tu biblioteca" (foto de perfil y "Ver todo").
- Nuevo botón de tachito para borrar descargas y para limpiar el historial de búsqueda de forma compacta.
- Lupas de búsqueda unificadas con fondo traslúcido, borrado limpio al cruzar la línea superior, etiquetas claras en Manga y selección múltiple de tags en Video.
- Sesión de Google / YouTube Music reforzada para reutilizar cookies guardadas sin forzar re-verificaciones innecesarias.

---

## Actualización desde versiones anteriores

- **Android / Android TV:** Instala el nuevo APK directamente encima de tu versión actual. Mantiene la misma firma y conserva tus playlists, descargas y sesión. A partir de `v1.0.4`, la app consulta automáticamente `releases/latest.json` para avisarte de futuras versiones.
- **Windows:** Ejecuta `Kmaron-v1.0.1-Windows-setup.exe` (o el `.msi`) encima de la instalación existente para actualizar conservando tu configuración.

---

## Verificación de integridad (SHA-256)

Consulta [`checksums/v1.0.4-sha256.txt`](checksums/v1.0.4-sha256.txt) o valida en PowerShell:

```powershell
Get-FileHash .\Kmaron-v1.0.4-Android.apk -Algorithm SHA256
```
