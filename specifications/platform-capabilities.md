# Capacidades y APIs de plataforma

## Objetivo

El lenguaje compartirá un núcleo portable y expondrá capacidades específicas mediante APIs declaradas. La disponibilidad de una capacidad no debe depender de suposiciones ocultas del desarrollador.

## Modelo propuesto

Cada API de plataforma debe declarar:
- Nombre y versión.
- Targets compatibles.
- Permisos requeridos.
- Si es síncrona o asíncrona.
- Errores posibles.
- Límites de recursos.
- Alternativa cuando la plataforma no la soporte.

## Familias de capacidades

- Archivos y almacenamiento local.
- Red y solicitudes.
- Notificaciones.
- Cámara y medios.
- Ubicación.
- Sensores.
- Portapapeles.
- Autenticación del sistema.
- Ventanas y ciclo de vida.
- Almacenamiento seguro.

Estas son categorías candidatas, no APIs aprobadas ni permisos concedidos automáticamente.

## Permisos

Las aplicaciones deben solicitar solo las capacidades necesarias. La autorización de una API debe respetar el sistema de permisos de cada plataforma. La interfaz no puede reemplazar controles del sistema operativo.

## Portabilidad

El código compartido debe poder consultar capacidades disponibles de forma explícita. Si una función no existe en un target, el compilador debe advertirlo o producir un error claro según el contexto.

## Pendiente

Definir catálogo inicial mínimo, sintaxis de importación, permisos declarativos, política de fallback y contratos de asincronía.
