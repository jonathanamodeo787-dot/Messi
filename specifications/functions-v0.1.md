# Funciones de MESSI — propuesta técnica 0.1

**Estado:** propuesta de diseño. No es una característica implementada ni una decisión confirmada.

## Objetivos

Las funciones permiten dividir la lógica en unidades reutilizables, recibir parámetros y devolver resultados. La sintaxis debe ser legible en español, explícita en sus tipos y compatible con el sistema de diagnóstico.

## Sintaxis propuesta

Se propone la palabra clave `funcion`, parámetros con nombre y tipo, tipo de retorno después de `->`, y `retornar` para devolver un resultado.

```messi
funcion calcular_total(precio: Numero, cantidad: Entero) -> Numero {
    retornar precio * cantidad
}

dato total = calcular_total(150.0, 3)
```

Una función sin valor de retorno podría declararse con el tipo `Vacio`:

```messi
funcion saludar(nombre: Texto) -> Vacio {
    gol "Hola " + nombre
}
```

El ejemplo de `gol` sigue siendo conceptual: su significado y su API definitiva están pendientes.

## Reglas propuestas

1. Cada función tiene un nombre único dentro de su ámbito.
2. Los parámetros se declaran en orden y cada uno tiene nombre y tipo.
3. Los argumentos posicionales se pasan en el mismo orden que los parámetros en 0.1.
4. La cantidad y los tipos de argumentos deben coincidir con la firma.
5. El tipo de retorno declarado debe coincidir con todos los caminos que retornan.
6. Una función cuyo retorno sea `Vacio` no produce un valor utilizable en una expresión.
7. Los parámetros son locales a la función.
8. Las variables locales no son visibles fuera de su función.
9. La recursión se permite en el diseño, pero la implementación inicial puede limitarse por seguridad de pila.
10. La evaluación de argumentos se realiza de izquierda a derecha.

## Funciones y efectos secundarios

Se recomienda distinguir conceptualmente:
- Funciones que calculan y devuelven valores.
- Procedimientos que realizan acciones y retornan `Vacio`.

No se propone imponer pureza en 0.1. Las operaciones de red, archivos, base de datos y UI deberán usar APIs explícitas y sus errores deberán tener contratos definidos. La firma podrá ampliarse más adelante con efectos y asincronía.

## Alcance y visibilidad

Propuesta:
- Una función declarada en el nivel superior de un módulo puede exportarse.
- Las funciones internas a un bloque son locales.
- La visibilidad pública/privada se define en el módulo, no mediante convenciones ocultas en el nombre.
- La sintaxis exacta de exportación queda coordinada con el documento de módulos.

## Casos inválidos que el compilador deberá detectar

```messi
funcion duplicar(valor: Entero) -> Entero {
    retornar valor + valor
}

dato resultado = duplicar("hola")
```

El argumento Texto no coincide con Entero.

```messi
funcion obtener() -> Entero {
    dato valor = 5
}
```

Falta un retorno válido en todos los caminos.

```messi
funcion sin_resultado() -> Vacio {
    retornar 10
}
```

No se puede devolver un valor desde una función declarada Vacio.

## Pendientes

- Confirmar los nombres de tipos incorporados y su capitalización.
- Decidir si se permiten parámetros opcionales, nombrados o valores predeterminados.
- Definir sobrecarga y funciones genéricas.
- Definir cierres y funciones como valores.
- Definir propagación de errores y excepciones.
- Definir asincronía y cancelación.
- Definir si los tipos pueden inferirse en parámetros o retornos.

## Criterio de aceptación

Antes de congelar esta propuesta, crear pruebas de análisis sintáctico, resolución de nombres, validación de firmas, retorno en todas las ramas, recursión y diagnósticos.
