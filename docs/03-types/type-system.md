# Sistema de tipos

## Objetivo

MESSI tendrá un sistema de tipos completo y extensible. Se contemplan valores primitivos, colecciones, objetos y tipos definidos por el usuario. La decisión de alcance está confirmada; las reglas exactas aún no.

## Familias previstas

- Primitivos: texto, número, booleano y ausencia de valor.
- Colecciones: listas y mapas/diccionarios.
- Estructuras: objetos y registros.
- Tipos definidos por el usuario.
- Tipos compuestos: opcionales, uniones o equivalentes, si la propuesta final los justifica.
- Tipos de plataforma para recursos como archivos, solicitudes o elementos visuales.

Los nombres y palabras reservadas definitivos quedan pendientes.

## Preguntas que debe resolver la especificación

- Tipado estático, dinámico o un modelo gradual.
- Inferencia y anotaciones explícitas.
- Conversión implícita y explícita.
- Nulabilidad y valores ausentes.
- Mutabilidad y tipos inmutables.
- Genéricos y restricciones.
- Compatibilidad estructural o nominal.
- Tipos para errores y resultados.
- Serialización segura en APIs y persistencia.

## Principios

- Evitar conversiones silenciosas que causen errores difíciles de detectar.
- Informar incompatibilidades antes de ejecutar cuando sea posible.
- Mantener diagnósticos precisos y accionables.
- Separar tipos del lenguaje de validación de datos externos.
- No prometer seguridad de tipos como sustituto de validación, autorización o pruebas.

## Estado

**Diseño pendiente.** No existe todavía una especificación formal de tipos ni un verificador implementado.
