# Arquitectura del compilador

## Objetivo

El compilador transforma programas MESSI en artefactos adecuados para uno o más targets. El lenguaje fuente será propio; la salida puede apoyarse en formatos y herramientas de plataforma existentes.

## Pipeline propuesto

1. **Carga del proyecto:** localizar archivos, configuración y dependencias.
2. **Análisis léxico:** convertir caracteres en tokens con rangos de origen.
3. **Análisis sintáctico:** construir un árbol sintáctico abstracto (AST).
4. **Análisis semántico:** resolver nombres, ámbitos, tipos y reglas del lenguaje.
5. **Representación intermedia:** normalizar el programa para optimizaciones y targets.
6. **Optimización:** aplicar transformaciones que preserven la semántica.
7. **Generación:** producir artefactos para el target elegido.
8. **Verificación:** validar salidas, mapas de origen y manifiestos.
9. **Empaquetado:** reunir recursos y metadatos para distribución.

## Módulos conceptuales

- Lexer y parser.
- AST y sistema de diagnóstico.
- Resolución de módulos e importaciones.
- Verificador semántico y de tipos.
- IR (representación intermedia).
- Optimizador.
- Backend por plataforma.
- Source maps y herramientas de depuración.

## Decisiones técnicas pendientes

Formato y estabilidad de IR, estrategia de generación web, integración con toolchains nativas, compilación incremental, caché, reproducibilidad, gestión de memoria, ABI, compatibilidad binaria y política de versiones.

## Implementación por etapas

Primero se debe implementar un subconjunto mínimo de la gramática, pruebas de lexer/parser y diagnósticos. Después se agrega semántica y un primer target ejecutable. La compilación multiplataforma se aborda cuando el núcleo sea estable.

## Restricción importante

Un compilador propio no significa que todos los backends deban escribirse desde cero. Es válido generar código intermedio o utilizar toolchains existentes, manteniendo MESSI como lenguaje fuente y definiendo claramente las dependencias.
