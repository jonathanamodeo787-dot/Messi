# MESSI CLI

## Objetivo

La interfaz de línea de comandos será la primera herramienta oficial del ecosistema. Permitirá crear proyectos, ejecutar, compilar, instalar paquetes y administrar aplicaciones.

## Grupos de funciones previstos

- Crear y configurar proyectos.
- Validar y analizar código.
- Ejecutar en modo desarrollo.
- Compilar para un target.
- Ejecutar pruebas.
- Gestionar dependencias.
- Inspeccionar diagnósticos.
- Empaquetar y publicar.
- Administrar configuración por entorno.

## Diseño de comandos

Los nombres y argumentos no están aprobados. Antes de estabilizarlos se definirán convenciones para ayuda, códigos de salida, logs, modo no interactivo, configuración, compatibilidad y seguridad.

## Calidad esperada

- Mensajes claros y accionables.
- Salidas reproducibles.
- Códigos de salida consistentes.
- Confirmación para operaciones destructivas.
- Modo CI sin interacción.
- Compatibilidad documentada entre versiones.

## Prioridad

La CLI precede al editor visual. Su primer alcance debe limitarse a crear, validar, compilar y ejecutar un proyecto mínimo.
