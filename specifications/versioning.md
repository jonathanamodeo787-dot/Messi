# Versionado y compatibilidad

## Objetivo

MESSI necesita una política explícita para evolucionar sintaxis, semántica, compilador, runtime y paquetes sin sorpresas para los proyectos.

## Propuesta

Adoptar versionado semántico para versiones estables:
- **MAJOR:** cambios incompatibles en lenguaje, APIs o formatos.
- **MINOR:** capacidades nuevas compatibles.
- **PATCH:** correcciones compatibles.

Durante etapas experimentales, usar una etiqueta previa a la versión estable y documentar que puede haber cambios incompatibles.

## Versiones separadas

Se deberá distinguir:
- Versión del lenguaje.
- Versión del compilador/CLI.
- Versión del runtime.
- Versión del manifiesto del proyecto.
- Versión de cada paquete.

No asumir que todas avanzan al mismo ritmo.

## Compatibilidad

El compilador debe indicar qué versiones de lenguaje y manifiesto acepta. Los cambios incompatibles deben tener:
- Nota de migración.
- Diagnósticos claros.
- Herramienta de migración cuando sea razonable.
- Ventana de soporte definida antes de estabilizar el ecosistema.

## Estabilidad

No declarar una API estable sin especificación, pruebas de conformidad y política de deprecación. Las funciones experimentales deben identificarse explícitamente.
