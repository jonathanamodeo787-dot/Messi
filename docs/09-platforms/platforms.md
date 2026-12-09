# Estrategia multiplataforma

## Plataformas objetivo

| Plataforma | Objetivo |
|---|---|
| Web | Aplicaciones ejecutadas en navegadores modernos. |
| Windows | Aplicaciones de escritorio. |
| Linux | Aplicaciones de escritorio. |
| macOS | Aplicaciones de escritorio. |
| Android | Aplicaciones móviles. |
| iOS | Aplicaciones móviles. |

## Estrategia

Compartir el núcleo del lenguaje, la lógica de negocio, los tipos y la mayor cantidad posible de módulos. Utilizar backends y adaptadores específicos para interfaz, sistema de archivos, notificaciones, almacenamiento seguro y otras APIs de plataforma.

## Realismo técnico

No todas las funciones estarán disponibles de igual manera en todos los targets. Cada API debe declarar disponibilidad, permisos, comportamiento alternativo y limitaciones. La compilación móvil y de escritorio puede requerir toolchains oficiales, firmas, certificados y equipos compatibles.

## Orden sugerido

1. Definir el núcleo independiente de plataforma.
2. Elegir un primer target y entregar un flujo completo.
3. Estabilizar pruebas y empaquetado.
4. Agregar escritorio mediante un adaptador.
5. Evaluar Android e iOS con sus toolchains y requisitos.
6. Mantener una matriz de compatibilidad por versión.

El orden final de plataformas todavía debe aprobarse.
