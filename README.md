# MESSI

**MESSI** es un lenguaje de programación en diseño para crear aplicaciones web completas y, progresivamente, aplicaciones de escritorio y móviles. Su propuesta combina una sintaxis nativa, una identidad futbolística usada con criterio y herramientas profesionales.

> **Estado actual:** especificación y documentación. Este repositorio no contiene todavía un compilador, runtime ni herramientas funcionales. Los ejemplos son conceptuales salvo que se indique expresamente lo contrario.

## Visión

Con MESSI se busca desarrollar sitios, aplicaciones, tiendas online, paneles administrativos, sistemas de gestión, APIs y servicios con un lenguaje integrado. El objetivo multiplataforma contempla web, escritorio (Windows, Linux y macOS) y móvil (Android e iOS).

El usuario escribe MESSI; sus herramientas traducen y ejecutan el programa en cada plataforma. La independencia se refiere a la experiencia y al lenguaje fuente, no a reinventar desde cero sistemas operativos, navegadores, motores de almacenamiento o protocolos existentes.

## Ejemplo conceptual

```messi
cancha "Mi aplicación" {
    pagina "Inicio" {
        titulo {
            texto: "Bienvenido"
        }

        componente boton {
            texto: "Entrar"
            camiseta {
                fondo: "#1677ff"
                color: "#ffffff"
                tamaño: 18
                borde: 8
            }
        }
    }
}
```

Este ejemplo ilustra decisiones de sintaxis ya tomadas; todavía no es ejecutable.

## Decisiones centrales

- Bloques con llaves; páginas dentro de una cancha.
- Componentes con componente nombre; propiedades con propiedad: valor.
- Estilos agrupados en camiseta.
- Variables con dato nombre = valor; reasignación directa.
- Condiciones si / sino; ciclos repetir, mientras y para ... en.
- Sistema de tipos extensible y compilación propia.
- Motor de ejecución propio, con optimizaciones por plataforma.
- Servidor, datos, interfaz visual y herramientas integradas como objetivos del lenguaje.
- CLI oficial y futuro editor visual MESSI Studio.
- Diagnóstico avanzado y ecosistema de paquetes MESSI Hub.
- Seguridad de dependencias desde el diseño.

## Documentación

### Diseño y arquitectura

- [Visión y principios](docs/01-vision/vision.md)
- [Registro de decisiones 001–025](docs/01-vision/decisions.md)
- [Sintaxis inicial](docs/02-language/syntax.md)
- [Palabras clave y vocabulario](docs/02-language/keywords.md)
- [Sistema de tipos](docs/03-types/type-system.md)
- [Arquitectura del compilador](docs/04-compiler/compiler.md)
- [Runtime y ejecución](docs/05-runtime/runtime.md)
- [Backend y servicios](docs/06-backend/backend.md)
- [Bases de datos](docs/07-database/database.md)
- [Motor visual](docs/08-visual/visual-engine.md)
- [Plataformas](docs/09-platforms/platforms.md)
- [Seguridad](docs/10-security/security.md)
- [Paquetes y MESSI Hub](docs/11-ecosystem/messi-hub.md)
- [CLI](docs/12-tooling/cli.md) · [MESSI Studio](docs/12-tooling/studio.md)
- [Hoja de ruta](docs/13-roadmap/roadmap.md)
- [Arquitectura general](architecture/overview.md)

### Especificaciones técnicas

- [Estado y criterios de madurez](specifications/status.md)
- [Especificación del lenguaje 0.1 — borrador](specifications/language-v0.1.md)
- [Reglas léxicas 0.1 — propuesta](specifications/lexical-rules-v0.1.md)
- [Gramática 0.1 — propuesta EBNF](specifications/grammar-v0.1.md)
- [Funciones 0.1 — propuesta](specifications/functions-v0.1.md)
- [Módulos e importaciones 0.1 — propuesta](specifications/modules-v0.1.md)
- [Modelo de funciones y módulos](specifications/functions-modules-model.md)
- [Registro de propuestas técnicas](specifications/decisions-technical.md)
- [Gramática inicial — borrador anterior](specifications/grammar-draft.md)
- [Semántica — borrador](specifications/semantics-draft.md)
- [Formato de proyecto](specifications/project-format.md)
- [Sistema de diagnósticos](specifications/diagnostics.md)
- [Estrategia de pruebas](specifications/testing-strategy.md)
- [Versionado y compatibilidad](specifications/versioning.md)
- [Capacidades de plataforma](specifications/platform-capabilities.md)

### Comunidad

- [Ejemplos conceptuales](examples/README.md)
- [Guía para contribuir](CONTRIBUTING.md)
- [Registro de cambios](CHANGELOG.md)

## Principios del proyecto

1. **Claridad primero:** el vocabulario futbolístico debe facilitar la comprensión, nunca esconder el propósito técnico.
2. **Coherencia:** sintaxis, tipos, herramientas, backend y diseño deben formar un ecosistema consistente.
3. **Seguridad por defecto:** permisos explícitos, validación y dependencias verificables.
4. **Portabilidad realista:** cada plataforma tendrá adaptadores, requisitos y límites documentados.
5. **Evolución incremental:** una base pequeña y comprobable antes de sumar funciones complejas.
6. **Transparencia:** una función documentada no se considera implementada hasta que exista código y pruebas.

## Estado de implementación

Actualmente el proyecto está en etapa de diseño. Las decisiones confirmadas describen la dirección del lenguaje; las decisiones técnicas pendientes deberán resolverse mediante especificaciones, prototipos y pruebas antes de comprometer compatibilidad.

## Licencia

Todavía no se eligió una licencia. Hasta que se incorpore una, no debe asumirse que el código o la documentación pueden reutilizarse bajo una licencia de código abierto.
