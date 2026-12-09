# Estrategia de pruebas

## Objetivo

Cada etapa de MESSI debe poder verificarse de forma repetible. Una característica no se considera terminada solo porque compile en una máquina.

## Capas de pruebas

1. **Unitarias:** lexer, parser, resolución, tipos y utilidades.
2. **Golden tests:** entrada y salida esperada de diagnósticos y AST serializados.
3. **Integración:** compilación de proyectos completos.
4. **Conformidad:** mismos resultados semánticos en todos los backends compatibles.
5. **Regresión:** errores corregidos no deben reaparecer.
6. **Seguridad:** entradas malformadas, límites, dependencias y permisos.
7. **Rendimiento:** mediciones reproducibles con cargas representativas.
8. **Accesibilidad:** navegación, foco, semántica y lectores de pantalla en interfaces.

## Corpus del lenguaje

Mantener ejemplos:
- Válidos: deben compilar y producir el resultado esperado.
- Inválidos: deben fallar con diagnóstico concreto.
- Límite: casos extremos de tamaño, anidamiento y Unicode.
- Compatibilidad: programas de versiones anteriores.

## Requisitos de CI

- Ejecutar pruebas en cada cambio.
- Formatear y analizar estáticamente el código de implementación.
- No publicar artefactos si fallan pruebas obligatorias.
- Registrar versiones de herramientas.
- Probar targets disponibles sin simular que un target no probado está soportado.

## Criterio de aceptación

Cada característica debe incluir especificación, implementación, pruebas positivas, pruebas negativas, diagnóstico documentado y limitaciones conocidas.
