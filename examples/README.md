# Ejemplos conceptuales

Los fragmentos de esta carpeta ilustran el diseño propuesto. **No son programas ejecutables** hasta que exista una gramática y una implementación que los soporten.

## Aplicación con páginas

```messi
cancha "Portal" {
    pagina "Inicio" {
        titulo {
            texto: "Bienvenido"
        }
    }

    pagina "Contacto" {
        titulo {
            texto: "Contactanos"
        }
    }
}
```

## Variables y condiciones

```messi
dato usuario = "Alex"
dato habilitado = verdadero

si habilitado {
    gol "Hola, " + usuario
} sino {
    gol "Acceso no disponible"
}
```

La concatenación y el significado exacto de `gol` todavía deben especificarse.

## Repeticiones

```messi
repetir 3 {
    // acción repetida
}

mientras conectado {
    // acción condicionada
}

para elemento en elementos {
    // procesar cada elemento
}
```

## Estilos de componente

```messi
componente boton {
    texto: "Continuar"
    camiseta {
        fondo: "#1677ff"
        color: "#ffffff"
        tamaño: 18
        borde: 8
    }
}
```

Los ejemplos evolucionarán junto con la especificación. Cuando haya un compilador, se agregarán pruebas ejecutables y resultados esperados.
