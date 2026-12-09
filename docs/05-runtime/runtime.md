# Runtime y modelo de ejecución

## Objetivo

MESSI tendrá un motor de ejecución propio que coordine los servicios del lenguaje y adapte el comportamiento a cada plataforma. La decisión 025 establece un modelo híbrido: compilador y runtime propios con optimizaciones específicas.

## Responsabilidades previstas

- Inicialización y ciclo de vida de la aplicación.
- Gestión de módulos y recursos.
- Estado y eventos.
- Errores en tiempo de ejecución.
- Tareas asíncronas y temporizadores.
- Integración con interfaz, red y persistencia.
- Adaptadores para cada plataforma.
- Límites de recursos y aislamiento cuando corresponda.

## Modelo multiplataforma

El núcleo compartido define semántica común. Los adaptadores conectan con capacidades de navegador, escritorio y móvil. Las diferencias entre plataformas deben exponerse de forma explícita y testeable.

## Concurrencia y asincronía

Quedan pendientes el modelo de tareas, cancelación, sincronización, manejo de errores asíncronos, acceso compartido al estado y reglas para evitar bloqueos.

## Uso de runtimes existentes

MESSI podrá apoyarse en Node.js u otros runtimes cuando sea conveniente. Eso no cambia el objetivo de que el usuario programe en MESSI ni obliga a implementar desde cero cada subsistema de bajo nivel.

## Estado

Arquitectura conceptual; no hay runtime implementado.
