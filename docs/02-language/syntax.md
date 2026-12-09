# Sintaxis inicial de MESSI

> Documento de diseño. La gramática completa todavía no está congelada y estos fragmentos no son ejecutables.

## Bloques

Todos los bloques estructurales usan llaves:

```messi
cancha "Mi aplicación" {
    pagina "Inicio" {
        // contenido
    }
}
```

## Aplicación y páginas

Una aplicación se organiza bajo una declaración principal `cancha`. Dentro se declaran páginas con `pagina`.

```messi
cancha "Portal" {
    pagina "Inicio" {
        titulo {
            texto: "Hola"
        }
    }

    pagina "Contacto" {
        titulo {
            texto: "Contactanos"
        }
    }
}
```

Queda pendiente especificar identificadores internos, rutas, página inicial, metadatos y navegación.

## Componentes y propiedades

```messi
componente tarjeta {
    titulo: "Noticias"
    texto: "Últimas novedades"
}
```

La forma exacta de instanciación, composición, slots, eventos y propiedades tipadas se definirá en una especificación posterior.

## Estilos

```messi
componente boton {
    texto: "Entrar"

    camiseta {
        fondo: "#1677ff"
        color: "#ffffff"
        tamaño: 18
        borde: 8
    }
}
```

Las unidades, nombres definitivos, herencia, cascada, responsive design y estados visuales siguen pendientes.

## Variables

```messi
dato nombre = "Alex"
dato edad = 16
dato activo = verdadero

nombre = "Sam"
```

La declaración usa `dato`; la reasignación utiliza el identificador directamente. Mutabilidad, constantes, ámbito y reglas de inicialización deben especificarse.

## Condiciones

```messi
si edad >= 18 {
    gol "Acceso permitido"
} sino {
    gol "Acceso restringido"
}
```

El ejemplo usa `gol` como salida conceptual; la semántica final de salida, logs y contenido de interfaz no está decidida.

## Repetición

```messi
repetir 3 {
    // bloque repetido
}

mientras conectado {
    // bloque mientras la condición sea verdadera
}

para nombre en nombres {
    // bloque por elemento
}
```

Deben definirse alcance de variables, control de ciclo, iterables, límites y comportamiento ante errores.

## Convenciones provisionales

- Identificadores legibles y consistentes.
- Texto entre comillas dobles en los ejemplos.
- Booleanos ilustrativos: `verdadero` y `falso`.
- Evitar puntuación obligatoria hasta que la gramática la establezca.
- Los comentarios de los ejemplos son explicativos; la sintaxis oficial de comentarios aún debe fijarse.
