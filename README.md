# NovaStore — Monorepo + App Store Personal

Repositorio listo para subir directo a GitHub (sin `node_modules` ni carpetas `build/`) y compilar tus APKs en la nube con **GitHub Actions**, sin necesidad de instalar Android Studio en tu PC.

## Estructura

```text
novastore-monorepo/
├── apps.json                     # Catálogo dinámico para NovaStore
├── .github/
│   └── workflows/
│       └── android.yml           # Compila APKs en la nube (por carpeta o manual)
└── apps/
    ├── auramusic/                # com.novastore.auramusic
    ├── novaoffice/               # com.novastore.novaoffice
    └── remote-tv/                # com.novastore.remotetv
```

Cada app dentro de `apps/` tiene su propio `applicationId` único para que puedas instalarlas todas al mismo tiempo en tu teléfono Android sin conflictos.

## Cómo compilar tus APKs en GitHub Actions

1. Sube estos archivos a un repositorio de GitHub (por ejemplo: `novastore-monorepo`).
2. Cada vez que hagas un cambio dentro de `apps/auramusic/`, `apps/novaoffice/` o `apps/remote-tv/`, el workflow compilará **automáticamente** solo la app modificada.
3. También puedes ir a la pestaña **Actions** → **Compilar APKs Android** → **Run workflow**:
   - Elige `all` o una app específica (`auramusic`, `novaoffice`, `remote-tv`).
   - Activa **¿Publicar APK también en GitHub Releases?** si quieres obtener el enlace directo permanente para `apps.json`.
4. Descarga tu `.apk` desde **Artifacts** (o desde **Releases** si activaste esa opción).

## Cómo conectar tu catálogo en NovaStore

1. Edita `apps.json` en la raíz del repositorio y reemplaza `TU_USUARIO` y los enlaces de descarga por tus URLs reales de **GitHub Releases**.
2. Abre la app **NovaStore**, toca el ícono de ajustes (arriba a la derecha) y pega la URL raw de tu archivo:
   ```text
   https://raw.githubusercontent.com/TU_USUARIO/novastore-monorepo/main/apps.json
   ```
3. Pulsa **Guardar y sincronizar**. ¡Listo! Cada cambio que hagas en `apps.json` aparecerá al instante.
