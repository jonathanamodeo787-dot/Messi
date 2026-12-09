# Especificación del lenguaje MESSI — borrador 0.1

**Estado:** borrador técnico para revisión. No es una gramática congelada ni una versión implementada.

## 1. Alcance

Este documento propone el primer subconjunto coherente del lenguaje: estructura de aplicación, páginas, componentes, propiedades, estilos, variables, expresiones, condiciones y ciclos. El objetivo es disponer de una base suficientemente pequeña para implementar lexer, parser y diagnósticos.

Quedan fuera de este primer subconjunto: backend, consultas de base de datos, autenticación, red, concurrencia avanzada, paquetes y compilación multiplataforma.

## 2. Principios normativos propuestos

- Las palabras clave se escriben en minúsculas.
- Los bloques se delimitan con llaves.
- Los nombres de identificadores distinguen mayúsculas y minúsculas.
- Las cadenas se delimitan con comillas dobles.
- Los booleanos se escriben `verdadero` y `falso`.
- Los ejemplos de esta especificación son propuestas hasta que se aprueben y se implementen.
- El parser debe informar errores con ubicación de origen.

## 3. Unidad de programa

Un archivo fuente contiene declaraciones. Un proyecto contiene uno o más archivos MESSI y un manifiesto. La forma definitiva de indicar el punto de entrada queda pendiente.

La estructura de aplicación propuesta es:

```messi
cancha "Portal" {
    pagina "Inicio" {
        titulo {
            texto: "Bienvenido"
        }
    }
}
```

Se debe definir si cada proyecto permite una sola declaración raíz, cómo se importan otras unidades y cómo se resuelven páginas.

## 4. Declaraciones propuestas

### Variables

```messi
dato contador = 0
contador = contador + 1
```

La declaración introduce un nombre en el ámbito actual. La asignación posterior modifica el valor si el tipo y las reglas de mutabilidad lo permiten.

### Componentes

```messi
componente saludo {
    texto: "Hola"
}
```

La declaración define una unidad visual reutilizable. Su mecanismo de creación/uso dentro de otras páginas debe especificarse antes de implementar.

### Estilos

```messi
camiseta {
    fondo: "#ffffff"
    color: "#111111"
}
```

El bloque se asocia a un componente o elemento visual según reglas aún pendientes.

## 5. Control de flujo propuesto

```messi
si conectado {
    gol "Conectado"
} sino {
    gol "Sin conexión"
}

repetir 3 {
    gol "Repetición"
}

mientras activo {
    // cuerpo del ciclo
}

para nombre en nombres {
    gol nombre
}
```

El significado de `gol` no está congelado. Debe decidirse si representa salida de consola, contenido visual o una operación distinta. No debe usarse como sustituto ambiguo de varias APIs.

## 6. Expresiones

Se espera soportar inicialmente:
- Literales de texto, número y booleanos.
- Referencias a variables.
- Agrupación con paréntesis.
- Operadores aritméticos.
- Comparaciones.
- Operadores lógicos.
- Llamadas y acceso a propiedades, cuando se especifiquen funciones y objetos.

La tabla de precedencia y asociatividad todavía no está aprobada. El parser no debe inferirla de los ejemplos.

## 7. Separación entre sintaxis y runtime

La gramática determina qué programas están bien formados. El análisis semántico determina si tienen sentido. El runtime define su comportamiento. Estas capas deben producir diagnósticos diferentes y no mezclarse en una única fase.

## 8. Criterios para declarar estable esta especificación

- Gramática formal completa para el subconjunto incluido.
- Ejemplos positivos y negativos.
- Precedencia y asociatividad definidas.
- Reglas de ámbitos, tipos y mutabilidad definidas.
- Suite de pruebas de parser.
- Política de compatibilidad y versionado.
- Implementación de referencia que pase las pruebas.
