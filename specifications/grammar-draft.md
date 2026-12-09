# Gramática inicial de MESSI — borrador EBNF

**Estado:** propuesta de trabajo. Los nombres de tokens y varias reglas deben validarse con pruebas antes de considerarse oficiales.

## Convenciones

- Los terminales se escriben entre comillas.
- `?` significa opcional.
- `*` significa cero o más repeticiones.
- `+` significa una o más repeticiones.
- Las producciones no resuelven por sí solas las reglas semánticas.

## Esqueleto de gramática

```ebnf
programa          = declaracion* ;

declaracion       = cancha
                  | dato
                  | componente
                  | sentencia ;

cancha            = "cancha" cadena bloque ;
pagina            = "pagina" cadena bloque ;
componente        = "componente" identificador bloque ;
camiseta          = "camiseta" bloque ;

bloque            = "{" elemento* "}" ;
elemento          = pagina
                  | componente
                  | camiseta
                  | propiedad
                  | dato
                  | sentencia ;

propiedad         = identificador ":" expresion separador? ;

dato              = "dato" identificador "=" expresion separador? ;
asignacion        = identificador "=" expresion separador? ;

sentencia         = condicion
                  | repetir
                  | mientras
                  | para
                  | expresion separador? ;

condicion         = "si" expresion bloque
                    ("sino" bloque)? ;

repetir           = "repetir" expresion bloque ;
mientras          = "mientras" expresion bloque ;
para              = "para" identificador "en" expresion bloque ;

expresion         = literal
                  | identificador
                  | "(" expresion ")"
                  | expresion operador expresion ;

literal           = cadena | numero | booleano ;
booleano          = "verdadero" | "falso" ;
cadena            = '"' caracter* '"' ;
identificador     = letra (letra | digito | "_")* ;
```

## Aspectos que la gramática todavía no resuelve

1. Cómo se separan sentencias sin punto y coma.
2. Si las nuevas líneas son tokens significativos.
3. Si las propiedades aceptan expresiones o solo valores.
4. Cómo se distingue una llamada de una referencia.
5. Cómo se declaran funciones y tipos.
6. Cómo se representa una lista u objeto literal.
7. Cómo se agrupan operadores y cuál es su precedencia.
8. Si se permiten declaraciones anidadas y en qué contextos.
9. Cómo se resuelve la ambigüedad entre propiedad y asignación.
10. Qué comentarios y escapes se admiten.

## Recomendación de implementación

No codificar esta EBNF como contrato definitivo. Primero preparar casos de prueba de cada construcción, resolver ambigüedades y recién entonces congelar una gramática versionada. El parser debe recuperar errores para mostrar más de un diagnóstico cuando sea seguro hacerlo.
