# Sistema de errores y diagnósticos

## Objetivo confirmado

MESSI contará con diagnósticos avanzados: códigos identificadores, ubicación exacta, explicaciones, sugerencias automáticas, resaltado y herramientas de diagnóstico.

## Formato conceptual

Un diagnóstico debería contener:
- Código estable.
- Severidad: error, advertencia o información.
- Mensaje breve.
- Explicación contextual.
- Archivo, línea, columna y rango.
- Fragmento de código relevante, cuando sea seguro.
- Sugerencia o corrección posible.
- Enlaces a documentación.

## Ejemplo ilustrativo

```text
MESSI-E1002: nombre no declarado
  archivo: src/main.messi
  ubicación: línea 8, columna 5

No se encontró el nombre "usuario" en este ámbito.

Sugerencia:
  Verificá que el nombre esté declarado o importado.
```

El código mostrado es ilustrativo; no constituye todavía un catálogo oficial.

## Catálogo

Los códigos deben ser estables y no reutilizarse para errores distintos. Las categorías candidatas:
- LEX: análisis léxico.
- SYN: sintaxis.
- SEM: semántica y nombres.
- TYP: tipos.
- RUN: ejecución.
- CFG: configuración.
- PKG: paquetes.
- PLT: plataforma.

La codificación final debe elegir un único formato coherente.

## Recuperación

El parser puede intentar recuperarse después de errores para informar varios problemas en una sola ejecución. La recuperación nunca debe inventar nodos que luego produzcan diagnósticos engañosos.

## Sugerencias automáticas

Las sugerencias deben tener confianza suficiente, explicar el cambio y evitar aplicar correcciones destructivas sin confirmación. La CLI podrá ofrecer vista previa; MESSI Studio podrá mostrar acciones de corrección.

## Pruebas

Cada diagnóstico debe probar:
- Código y severidad.
- Archivo y rango.
- Mensaje estable o contrato equivalente.
- No generar cascadas de errores innecesarias.
- Comportamiento en archivos con Unicode y finales de línea distintos.
