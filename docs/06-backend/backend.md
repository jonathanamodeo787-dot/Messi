# Backend y servicios

## Objetivo

MESSI pretende permitir la creación de servidores, APIs y aplicaciones full-stack desde un mismo proyecto.

## Capacidades previstas

- Definición de rutas y controladores.
- Validación de entradas y respuestas.
- Middleware o mecanismos equivalentes.
- Autenticación y autorización.
- Sesiones y gestión de identidad.
- Acceso a bases de datos.
- Tareas en segundo plano.
- WebSockets o mecanismos de tiempo real.
- Configuración por entorno.
- Logs, métricas y manejo de errores.

## Principios de seguridad

- Validar toda entrada no confiable.
- Autenticar no equivale a autorizar.
- Denegar por defecto y aplicar mínimo privilegio.
- Mantener secretos fuera del código y del control de versiones.
- Usar conexiones cifradas y almacenamiento seguro de credenciales.
- Registrar eventos sin filtrar secretos ni datos sensibles.

## Diseño pendiente

Deben definirse el modelo de rutas, ciclo de solicitud, contratos de middleware, inyección de dependencias, configuración, límites de recursos, despliegue, escalado y compatibilidad con proveedores externos.

## Motor propio y Node.js

La decisión del proyecto es diseñar un motor de servidor propio y permitir aprovechar Node.js cuando resulte útil. La implementación debe comparar costo, rendimiento, seguridad y mantenimiento antes de elegir qué componentes conviene desarrollar o reutilizar.
