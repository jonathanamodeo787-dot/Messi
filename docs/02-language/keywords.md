# Vocabulario y palabras clave

El lenguaje tendrá vocabulario propio, pero cada palabra reservada debe tener una única función gramatical y semántica documentada. Esta lista separa decisiones confirmadas de candidatos.

## Confirmadas por uso en ejemplos

| Palabra | Uso acordado hasta ahora |
|---|---|
| `cancha` | Declaración raíz de una aplicación. |
| `pagina` | Declaración de una página dentro de una aplicación. |
| `componente` | Declaración de un componente. |
| `camiseta` | Bloque de estilos de un componente. |
| `dato` | Declaración de variable. |
| `si` / `sino` | Condición y rama alternativa. |
| `repetir` | Ciclo de repetición determinada. |
| `mientras` | Ciclo condicionado. |
| `para ... en` | Iteración sobre una colección. |

## Candidatas para evaluación

| Área | Candidatas | Observación |
|---|---|---|
| Estructura | `equipo`, `alineacion`, `tribuna`, `vestuario` | No reservar hasta definir semántica. |
| Contenido | `titular`, `gol`, `foto`, `video`, `escudo`, `marcador`, `tabla`, `lista` | Distinguir elemento visual, salida y dato. |
| Lógica | `pase`, `regate`, `convocar`, `devolver`, `esperar`, `importar` | Algunas pueden ser funciones o instrucciones. |
| Eventos | `asistencia`, `capitan`, `al_pulsar`, `al_cargar`, `avisar`, `navegar` | Definir modelo de eventos y asincronía. |
| Diseño | `zurda`, `dorsal`, `posicion`, `formacion`, `ritmo`, `estadio`, `balon` | Evitar metáforas ambiguas. |
| Valores especiales | `leo`, `pulga`, `champions`, `amistoso` | No son palabras reservadas aprobadas. |

## Reglas para aceptar una palabra

1. Debe expresar un concepto técnico claro.
2. Debe ser fácil de leer en código real.
3. No debe duplicar una palabra existente sin una razón fuerte.
4. Su significado debe ser consistente en todos los módulos.
5. Debe tener ejemplos y mensajes de error.
6. La metáfora futbolística nunca debe ocultar una operación sensible o peligrosa.

La lista candidata no forma parte de la gramática oficial.
