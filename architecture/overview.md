# Arquitectura general propuesta

## Vista lógica

```text
Proyecto MESSI
    |
    v
CLI / MESSI Studio
    |
    v
Carga y resolución de módulos
    |
    v
Lexer -> Parser -> AST
    |
    v
Análisis semántico y de tipos
    |
    v
Representación intermedia
    |
    v
Optimizador
    |
    +----> Backend web
    +----> Backend escritorio
    +----> Backend móvil
    |
    v
Runtime y adaptadores de plataforma
    |
    +----> Interfaz visual
    +----> Servicios de red
    +----> Persistencia
    +----> Capacidades del dispositivo
```

## Capas

- **Lenguaje:** gramática, semántica, tipos y módulos.
- **Toolchain:** lexer, parser, análisis, compilación y empaquetado.
- **Runtime:** ciclo de vida, eventos, estado y servicios comunes.
- **Plataformas:** adaptadores para APIs y distribución.
- **Ecosistema:** CLI, Studio, paquetes y Hub.

## Límites arquitectónicos

La arquitectura es una hipótesis de organización, no una implementación. Las dependencias entre capas deberán definirse mediante interfaces pequeñas. La lógica de negocio debe permanecer portable cuando sea posible; el acceso a capacidades específicas se realizará mediante APIs declaradas.

## Riesgos

- Alcance demasiado amplio antes de validar el núcleo.
- Intentar desarrollar todos los backends simultáneamente.
- Duplicar herramientas existentes sin beneficio.
- Inconsistencias entre compilador y runtime.
- Complejidad de seguridad y actualizaciones del ecosistema.

La mitigación principal es construir un vertical slice mínimo y funcional antes de ampliar targets y módulos.
