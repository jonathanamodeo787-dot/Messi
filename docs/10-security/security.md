# Seguridad del lenguaje y del ecosistema

## Objetivo

La seguridad debe formar parte del diseño del lenguaje, runtime, backend, sistema de datos, CLI, editor y registro de paquetes.

## Paquetes y dependencias

La decisión 021 contempla:
- Análisis automático de código.
- Detección de patrones potencialmente peligrosos.
- Versiones verificadas.
- Reputación y trazabilidad de autores.
- Advertencias antes de instalar paquetes sospechosos.

Estos controles reducen riesgos, pero no garantizan que un paquete sea seguro. Deben documentarse límites, falsos positivos y mecanismos de reporte.

## Controles técnicos propuestos

- Lockfile reproducible y hashes de dependencias.
- Firma de publicaciones y verificación de integridad.
- Permisos declarados para capacidades sensibles.
- Auditoría de dependencias transitivas.
- Separación entre código de compilación y ejecución.
- Sandboxing donde sea viable.
- Gestión de secretos fuera del repositorio.
- Actualizaciones de seguridad y avisos de vulnerabilidad.
- Política de divulgación responsable.

## Seguridad de aplicaciones

MESSI debe ofrecer mecanismos seguros, pero no puede garantizar que cualquier aplicación escrita con él sea segura. Los desarrolladores deben validar entradas, autorizar acciones en el servidor, proteger sesiones y revisar permisos.

## Pendiente

Modelo de capacidades, política de permisos, sandbox, formato de firma, niveles de confianza, proceso de respuesta a incidentes y política de soporte de versiones.
