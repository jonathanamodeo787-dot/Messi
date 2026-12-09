# Formato de proyecto MESSI — propuesta

**Estado:** propuesta inicial, pendiente de validación con la CLI.

## Objetivos

- Estructura simple para proyectos pequeños.
- Separación entre fuente, recursos, pruebas y configuración.
- Configuración reproducible.
- Posibilidad de ampliar el proyecto sin cambiar su identidad.

## Estructura sugerida

```text
mi-proyecto/
├── messi.project
├── src/
│   ├── main.messi
│   └── pages/
├── assets/
├── tests/
├── packages/
├── build/
└── .gitignore
```

## Manifiesto

El archivo `messi.project` contendrá metadatos del proyecto. Formato, esquema y campos definitivos todavía no están decididos.

Campos candidatos:
- Identificador único del proyecto.
- Nombre visible.
- Versión.
- Versión mínima del compilador.
- Archivo de entrada.
- Targets habilitados.
- Dependencias directas.
- Configuración por entorno.
- Permisos/capacidades solicitadas.

No incluir secretos, contraseñas ni tokens en el manifiesto.

## Directorios

- `src/`: código fuente.
- `assets/`: imágenes, fuentes y recursos.
- `tests/`: pruebas.
- `packages/`: no debe asumirse como carpeta de dependencias instalada; la ubicación final de caché/paquetes queda pendiente.
- `build/`: artefactos generados, normalmente excluidos del control de versiones.

## Reproducibilidad

El proyecto deberá fijar las versiones de dependencias mediante un lockfile. Las compilaciones deben registrar versión de compilador, target y opciones relevantes.

## Pendiente

Definir extensión de archivos, formato del manifiesto, esquema validable, convención de módulos, resolución de rutas, lockfile, exclusiones y migraciones de proyecto.
