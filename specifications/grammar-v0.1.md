# Gramática de MESSI 0.1 — propuesta EBNF

**Estado:** propuesta técnica. Depende de las reglas léxicas de lexical-rules-v0.1.md. No es una gramática congelada.

## Alcance

Cubre aplicación, páginas, componentes, estilos, variables, asignaciones, condiciones, ciclos y expresiones básicas. No define todavía funciones, imports, tipos personalizados, llamadas generales, APIs de backend ni concurrencia.

## Convenciones

Los nombres en MAYÚSCULAS representan categorías de tokens. Los terminales aparecen entre comillas. ? significa opcional; * cero o más; + una o más. NL representa un separador producido por el lexer según las reglas de salto de línea.

## Gramática

    programa          = separadores? declaracion_raiz (separadores declaracion_raiz)* separadores? EOF ;
    declaracion_raiz  = cancha | declaracion_dato ;

    cancha            = "cancha" CADENA bloque ;
    pagina            = "pagina" CADENA bloque ;
    componente        = "componente" IDENTIFICADOR bloque ;
    camiseta          = "camiseta" bloque ;

    bloque            = "{" separadores? elemento* "}" ;
    elemento          = pagina | componente | camiseta | propiedad
                      | declaracion_dato | asignacion | sentencia ;

    propiedad         = IDENTIFICADOR ":" expresion terminador ;
    declaracion_dato  = "dato" IDENTIFICADOR "=" expresion terminador ;
    asignacion        = IDENTIFICADOR "=" expresion terminador ;

    sentencia         = condicion | ciclo_repetir | ciclo_mientras
                      | ciclo_para | expresion terminador ;

    condicion         = "si" expresion bloque ("sino" (bloque | condicion))? ;
    ciclo_repetir     = "repetir" expresion bloque ;
    ciclo_mientras    = "mientras" expresion bloque ;
    ciclo_para        = "para" IDENTIFICADOR "en" expresion bloque ;

    expresion         = expresion_logica ;
    expresion_logica  = expresion_igualdad (("y" | "o") expresion_igualdad)* ;
    expresion_igualdad= expresion_comparacion (("==" | "!=") expresion_comparacion)* ;
    expresion_comparacion = expresion_aditiva (("<" | "<=" | ">" | ">=") expresion_aditiva)* ;
    expresion_aditiva = expresion_multiplicativa (("+" | "-") expresion_multiplicativa)* ;
    expresion_multiplicativa = expresion_unaria (("*" | "/" | "%") expresion_unaria)* ;
    expresion_unaria  = ("-" | "no") expresion_unaria | primaria ;
    primaria          = NUMERO | CADENA | BOOLEANO | IDENTIFICADOR
                      | "(" expresion ")" ;

    terminador        = NL | ";" ;
    separadores       = (NL | ";")* ;

## Restricciones semánticas adicionales

La EBNF no expresa todas las reglas contextuales. El análisis semántico debe comprobar:

1. Que el perfil de aplicación 0.1 tenga una única declaración raíz cancha.
2. Que pagina aparezca dentro de cancha.
3. Que camiseta aparezca en un contexto visual permitido.
4. Que no se repitan propiedades únicas en un mismo bloque.
5. Que los nombres no colisionen dentro del mismo ámbito.
6. Que las condiciones produzcan booleanos.
7. Que repetir reciba una cantidad entera no negativa.
8. Que para recorra un valor iterable.

Estas condiciones deben producir diagnósticos semánticos, no errores del lexer.

## Precedencia propuesta

De menor a mayor: o; y; igualdad; comparación; suma y resta; multiplicación, división y módulo; operadores unarios; agrupación y valores primarios.

Los operadores binarios se proponen asociativos a izquierda. Las comparaciones encadenadas deben rechazarse o requerir agrupación explícita; falta fijar la regla mediante pruebas.

## Ejemplos

    cancha "Mi aplicación" {
        pagina "Inicio" {
            titulo {
                texto: "Bienvenido"
            }
            componente boton {
                texto: "Entrar"
                camiseta {
                    fondo: "#1677ff"
                    color: "#ffffff"
                }
            }
        }
    }

    dato precio = 120
    dato cantidad = 2
    dato total = precio * cantidad

    si total >= 200 y verdadero {
        gol "Compra grande"
    } sino {
        gol "Compra normal"
    }

El ejemplo de gol es conceptual y no define todavía una API de salida.

## Casos que deben rechazarse

    si 10 {
    }

Debe rechazarse si las condiciones exigen booleanos.

    dato total = 10 +

Debe producir un error sintáctico que indique que falta una expresión después del operador.

## Limitaciones

No hay funciones, parámetros, llamadas generales, listas ni objetos literales, tipos explícitos, imports, retorno ni control de interrupción de ciclos. La gramática de propiedades visuales necesita un catálogo de nodos y propiedades. La interacción entre NL y expresiones multilínea requiere pruebas.

## Criterio de aprobación

Cada producción debe tener pruebas positivas y negativas; el parser debe producir árboles reproducibles y diagnósticos con ubicación verificable. Solo entonces podrá declararse estable.
