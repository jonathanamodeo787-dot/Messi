# Reglas léxicas de MESSI 0.1

**Estado:** propuesta técnica para revisión; todavía no es un contrato estable.

## Codificación e identificadores

- Los archivos fuente usan UTF-8.
- Se propone normalización Unicode NFC.
- Los identificadores distinguen mayúsculas y minúsculas.
- Comienzan con una letra o guion bajo y continúan con letras, dígitos o guion bajo.
- Las palabras clave se escriben en minúsculas y no pueden usarse como identificadores.
- El alcance de letras Unicode en identificadores queda pendiente de validación.

## Espacios y saltos de línea

- Espacios y tabulaciones separan tokens y se ignoran fuera de cadenas.
- Propuesta: el salto de línea separa instrucciones cuando la expresión anterior está completa.
- Después de un operador binario, una coma o un punto de acceso, el salto de línea continúa la expresión.
- Dentro de bloques, los saltos de línea separan instrucciones y propiedades.
- El punto y coma puede usarse como terminador explícito opcional.
- El estilo recomendado es una instrucción por línea.

## Comentarios

Propuesta para 0.1:
- Comentario de línea: // hasta el final de la línea.
- Comentario de bloque: /* hasta */.
- Los comentarios de bloque no se anidan.
- Los delimitadores dentro de cadenas no inician comentarios.

## Cadenas

- Delimitador: comillas dobles.
- No se admiten saltos de línea literales dentro de una cadena en 0.1.
- Escapes propuestos: comilla doble, barra invertida, nueva línea, retorno de carro, tabulación y Unicode mediante \u{HEX}.
- Un escape desconocido o una cadena sin cerrar genera error léxico con ubicación exacta.

## Números y booleanos

- Enteros decimales: uno o más dígitos.
- Decimales: dígitos, punto y uno o más dígitos.
- No se propone notación científica para 0.1.
- El signo negativo es un operador unario.
- Booleanos: verdadero y falso.
- No se admiten separadores de miles ni coma decimal.

## Operadores propuestos

| Grupo | Tokens |
|---|---|
| Aritméticos | +, -, *, /, % |
| Comparación | ==, !=, <, <=, >, >= |
| Lógicos | y, o, no |
| Asignación | = |
| Estructurales | { }, ( ), [ ], :, ,, ., ; |

El lexer aplica coincidencia más larga: >= debe ser un token, no dos tokens separados.

## Diagnósticos léxicos mínimos

Detectar carácter inválido, cadena sin cerrar, escape desconocido, número mal formado y comentario de bloque sin cerrar. Cada diagnóstico incluye código, archivo, línea y columna.

## Ejemplos

Válido:

    dato intentos = 3
    dato activo = verdadero
    dato precio = 12.50

Inválido:

    dato texto = "sin cerrar
    dato precio = 12,50

## Pendientes

Confirmar Unicode en identificadores, regla exacta de inserción de separadores, notación científica, cadenas multilínea y casos límite de comentarios junto a expresiones.
