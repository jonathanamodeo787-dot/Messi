# Semántica inicial — borrador

**Estado:** propuesta. Describe preguntas y reglas candidatas, no comportamiento ya implementado.

## 1. Identificadores y ámbitos

Propuesta:
- Los identificadores distinguen mayúsculas y minúsculas.
- Una declaración crea un nombre en un ámbito.
- Los bloques pueden crear ámbitos locales, si el diseño final lo confirma.
- Una declaración duplicada en el mismo ámbito genera error.
- La resolución de nombres debe ser determinista.

Pendiente: shadowing, ámbito de páginas/componentes, módulos y visibilidad pública/privada.

## 2. Variables y mutabilidad

La sintaxis acordada es `dato nombre = valor` y la reasignación es `nombre = valor`. Falta decidir si todas las variables son mutables o si habrá una forma separada de declarar constantes. La implementación debe rechazar reasignaciones incompatibles con el tipo.

## 3. Valores y tipos

Se contemplan texto, números, booleanos, colecciones, objetos y tipos definidos por el usuario. Deben definirse:
- Representación numérica y límites.
- Nulabilidad.
- Igualdad y comparación.
- Conversión y coerción.
- Copia frente a referencia.
- Serialización y deserialización.

## 4. Condiciones

La condición de `si` debe tener un criterio inequívoco de verdad. Recomendación: exigir booleano en vez de convertir silenciosamente cualquier valor. La decisión final debe aparecer en la especificación de tipos.

## 5. Ciclos

- `repetir`: cantidad de iteraciones determinada.
- `mientras`: evalúa una condición antes de cada iteración.
- `para ... en`: itera sobre una colección o iterable.

Pendiente: evaluación única o repetida de expresiones, variables de iteración, modificación de la colección durante el recorrido y mecanismos de interrupción/continuación.

## 6. Orden de evaluación

Debe especificarse si los argumentos y operandos se evalúan de izquierda a derecha. Se recomienda un orden determinista para que el comportamiento no dependa del backend.

## 7. Errores

Distinguir:
- Error léxico: carácter o token inválido.
- Error sintáctico: estructura no permitida por la gramática.
- Error semántico: nombre, tipo o uso incorrecto.
- Error de ejecución: operación que falla durante la ejecución.
- Error de entorno: herramienta, archivo, permisos o plataforma.

## 8. Efectos secundarios

La salida, red, archivos, base de datos y cambios de interfaz son efectos observables. Deben declararse y controlarse mediante APIs claras. No deben esconderse bajo palabras ambiguas.

## 9. Regla de compatibilidad

Un cambio semántico incompatible requiere una nueva versión mayor de la especificación o un mecanismo de migración explícito.
