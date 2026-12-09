# Registro de propuestas técnicas de MESSI 0.1

**Estado:** propuestas de trabajo. No reemplazan las decisiones confirmadas 001–025.

Este registro separa los acuerdos de producto ya tomados de las decisiones técnicas que todavía necesitan validación con ejemplos, pruebas y prototipos.

## Propuestas para el primer núcleo

| ID | Tema | Propuesta para 0.1 | Estado |
|---|---|---|---|
| T001 | Codificación | UTF-8 y normalización NFC | Por validar |
| T002 | Identificadores | Sensibles a mayúsculas; letras, dígitos y guion bajo | Por validar |
| T003 | Comentarios | // y /* ... */; sin anidamiento | Por validar |
| T004 | Cadenas | Comillas dobles y escapes explícitos | Por validar |
| T005 | Separación | Nueva línea como separador contextual; ; opcional | Por validar |
| T006 | Números | Enteros y decimales con punto | Por validar |
| T007 | Condiciones | Solo booleanos, sin conversiones implícitas | Por validar |
| T008 | Operadores | Precedencia documentada y asociatividad a izquierda | Por validar |
| T009 | Ámbito | Declaraciones locales al bloque | Pendiente |
| T010 | Mutabilidad | dato mutable; constante explícita por definir | Pendiente |
| T011 | Salida | Separar salida de consola y contenido visual | Pendiente |
| T012 | Funciones | Declaración, parámetros, retorno y llamadas | Pendiente |
| T013 | Colecciones | Sintaxis literal de listas y objetos | Pendiente |
| T014 | Módulos | Imports, exports y resolución de rutas | Pendiente |
| T015 | Errores | Códigos estables y ubicaciones de origen | Alineado con decisión 019 |

## El significado de gol

Los ejemplos anteriores usan gol como si fuera una operación de salida, pero no se confirmó su significado. No conviene que una palabra futbolística represente indistintamente escribir en consola, mostrar texto en una página y registrar eventos.

Propuesta: reservar gol para una operación de salida de diagnóstico/consola solo si el diseño final lo justifica, y definir por separado la creación de contenido visual dentro de componentes. Hasta entonces, los ejemplos con gol son conceptuales.

## Orden de trabajo recomendado

1. Aprobar las reglas léxicas con ejemplos límite.
2. Implementar un lexer pequeño y probar tokens y ubicaciones.
3. Aprobar la gramática del núcleo y sus árboles sintácticos.
4. Definir funciones, colecciones y módulos.
5. Cerrar tipos, ámbitos y mutabilidad.
6. Definir la semántica de interfaz y salida.
7. Diseñar la representación intermedia y el primer compilador.

## Gobierno de decisiones

Una propuesta pasa a decisión confirmada solo cuando se valida expresamente y se actualiza el registro principal. La presencia de una propuesta en una especificación no la convierte automáticamente en una decisión definitiva.
