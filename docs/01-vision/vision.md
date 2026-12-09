# Visión de MESSI

## Propósito

MESSI aspira a ser un lenguaje de propósito práctico para construir productos digitales completos. Su identidad se inspira en el fútbol, pero su diseño debe cumplir estándares de legibilidad, previsibilidad, seguridad y mantenibilidad propios de una herramienta de software.

## Usuarios y proyectos objetivo

- Personas que comienzan a programar y necesitan una sintaxis consistente.
- Desarrolladores que crean sitios y aplicaciones.
- Equipos que mantienen paneles, sistemas internos y servicios.
- Proyectos que necesitan compartir lógica entre web, escritorio y móvil.

## Alcance funcional deseado

El lenguaje contempla interfaz, lógica, estado, navegación, persistencia, autenticación, permisos, APIs, tareas asíncronas y comunicación en tiempo real. Estas capacidades no están implementadas todavía y requieren módulos separados con contratos claros.

## Identidad futbolística

Las metáforas futbolísticas deben ser memorables y coherentes. Los nombres técnicos importantes tendrán documentación precisa, ejemplos y mensajes de error comprensibles. Se evitarán sinónimos innecesarios y palabras que puedan tener varios significados.

## Independencia e interoperabilidad

La experiencia principal será nativa de MESSI: el programador no tendrá que escribir HTML, CSS o JavaScript para construir una aplicación MESSI. Sin embargo, MESSI no debe aislarse del ecosistema real. Se diseñarán puentes opcionales con tecnologías existentes, bibliotecas y servicios cuando aporten valor. El compilador podrá generar artefactos compatibles con plataformas existentes.

## No objetivos iniciales

- No prometer que una sola versión compilará de inmediato para todas las plataformas.
- No construir desde cero un navegador, sistema operativo, motor de base de datos o protocolo de red.
- No garantizar seguridad solo por usar una sintaxis propia.
- No sumar palabras futbolísticas si vuelven el código menos claro.
- No declarar estable una característica antes de probarla.

## Criterios de éxito

1. Gramática pequeña, consistente y documentada.
2. Compilador determinista con errores útiles.
3. Semántica de tipos y ejecución especificada.
4. Primer objetivo de plataforma funcional y testeable.
5. Herramientas reproducibles para crear, compilar y ejecutar proyectos.
6. Seguridad y compatibilidad evaluadas con pruebas.
