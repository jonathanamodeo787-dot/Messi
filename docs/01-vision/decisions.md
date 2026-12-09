# Registro de decisiones de diseño

Este documento registra las 25 decisiones confirmadas durante la etapa inicial de diseño. «Confirmada» significa que expresa una preferencia de producto o dirección acordada; no significa que esté implementada ni que todos sus detalles técnicos estén resueltos.

| ID | Decisión confirmada | Consecuencia de diseño |
|---|---|---|
| 001 | Desarrollo web completo | Sitios, tiendas, aplicaciones y paneles son objetivos principales. |
| 002 | Se planteó inicialmente un enfoque híbrido | La compatibilidad con HTML/CSS/JS se conserva como interoperabilidad opcional; la sintaxis fuente principal será nativa de MESSI (ver 014). |
| 003 | Estilo profesional y futbolístico | El vocabulario deportivo se usa donde sea claro y útil. |
| 004 | Bloques con llaves `{ }` | Las estructuras de bloque usan delimitadores uniformes. |
| 005 | Componentes con `componente nombre { ... }` | Las propiedades se declaran dentro del bloque. |
| 006 | Estilos dentro de `camiseta { ... }` | La presentación de un componente se agrupa en un bloque propio. |
| 007 | Una aplicación tiene una `cancha` principal y páginas `pagina` | La estructura superior organiza las páginas de la aplicación. |
| 008 | Variables con `dato nombre = valor` | Se adopta una palabra explícita para declarar variables. |
| 009 | Reasignación directa | Una variable existente se actualiza con `nombre = valor`. |
| 010 | Sistema de tipos completo y extensible | Se contemplan tipos básicos, colecciones, objetos y tipos definidos por el usuario. |
| 011 | Condiciones `si` / `sino` | La selección usa bloques delimitados por llaves. |
| 012 | Tres estructuras de repetición | `repetir`, `mientras` y `para ... en` cubren distintos patrones. |
| 013 | Lenguaje compilado | El código MESSI se transforma a artefactos ejecutables por las plataformas objetivo. |
| 014 | Independencia completa como objetivo | El código de aplicación se escribe en MESSI; las integraciones con lenguajes externos serán opcionales. |
| 015 | Alcance full-stack | Se incluyen como objetivos backend, APIs, autenticación, datos y tiempo real. |
| 016 | Sistema de datos con comandos propios | MESSI expondrá una API de datos nativa; el almacenamiento podrá delegarse a motores existentes. |
| 017 | Motor de servidor propio, con posible uso de Node.js | MESSI define su modelo de servidor y puede apoyarse en runtimes existentes cuando convenga. |
| 018 | CLI y editor visual oficial | La CLI se prioriza; el editor se denomina provisionalmente MESSI Studio. |
| 019 | Errores y depuración avanzados | Códigos, ubicación exacta, explicaciones, sugerencias y diagnósticos. |
| 020 | Ecosistema de paquetes | Administrador de dependencias y registro central MESSI Hub. |
| 021 | Seguridad de paquetes | Análisis, versiones verificadas, reputación y advertencias de riesgo. |
| 022 | Multiplataforma | Web, escritorio Windows/Linux/macOS y móvil Android/iOS como objetivos. |
| 023 | Motor visual completo | Componentes, layouts, temas, animaciones y diseño adaptable. |
| 024 | Organización inteligente de proyectos | Estructura estándar, módulos, importaciones y configuración por entorno, personalizable. |
| 025 | Ejecución híbrida avanzada | Compilador propio, runtime propio y optimizaciones específicas por plataforma. |

## Resolución de la tensión 002 / 014

La decisión inicial 002 proponía un lenguaje híbrido que pudiera incorporar HTML, CSS y JavaScript. La decisión posterior 014 fijó como objetivo que MESSI sea independiente y que el desarrollador escriba código MESSI nativo. Se interpreta la compatibilidad inicial como **interoperabilidad opcional**, no como requisito para programar. El diseño deberá definir límites, aislamiento, seguridad y versiones de esos puentes.

## Detalle técnico aún pendiente

Las decisiones de producto no fijan por sí solas: gramática completa, precedencia de operadores, mutabilidad y alcance, inferencia de tipos, gestión de memoria, formato intermedio, ABI, modelo de concurrencia, almacenamiento físico, protocolos, empaquetado, firma de paquetes, targets de compilación ni política de compatibilidad. Estos temas requieren propuestas técnicas y pruebas.

## Cómo cambiar una decisión

Una modificación futura debe registrar: contexto, alternativas consideradas, decisión, ventajas, costos, impacto de compatibilidad y estado. No se deben borrar decisiones históricas; se marcan como reemplazadas y se enlaza la nueva decisión.
