# Sistema de bases de datos

## Objetivo

MESSI ofrecerá una interfaz nativa para modelar y operar datos: crear estructuras, insertar, consultar, actualizar, eliminar, relacionar registros y administrar usuarios y permisos.

## Alcance previsto

- Definición de bases, tablas o colecciones y campos.
- Tipos, restricciones e índices.
- Operaciones CRUD.
- Consultas filtradas y ordenadas.
- Relaciones y referencias.
- Transacciones.
- Migraciones y versionado de esquemas.
- Usuarios, roles y permisos.
- Copias de seguridad y restauración.
- Integración con servicios backend.

## Qué significa «sistema propio»

La decisión 016 se refiere a comandos, API y experiencia de datos nativos de MESSI. **No implica crear desde cero un motor de almacenamiento físico.** La persistencia podrá utilizar motores existentes mediante adaptadores. La selección debe priorizar confiabilidad, seguridad, portabilidad, rendimiento y facilidad de mantenimiento.

## Seguridad

- Consultas parametrizadas o APIs que eviten inyección.
- Autorización en el servidor, no solo en la interfaz.
- Separación de credenciales por entorno.
- Cifrado en tránsito y opciones de cifrado en reposo.
- Políticas de acceso por rol y, cuando sea necesario, por registro.
- Migraciones revisables y respaldos comprobables.

## Pendiente

Modelo relacional/documental, lenguaje de consulta, transacciones, consistencia, migraciones, adaptadores oficiales, pooling, replicación y límites del sistema.
