# Motor visual

## Objetivo

MESSI tendrá un sistema visual propio para construir interfaces adaptables con componentes reutilizables y estilos declarativos.

## Decisiones confirmadas

- Propiedades de diseño nativas.
- Animaciones y transiciones.
- Temas.
- Layouts adaptables.
- Componentes reutilizables.
- Sistema de diseño.
- Integración con MESSI Studio.

## Sintaxis inicial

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

Es una muestra conceptual. No define aún unidades, cascada, herencia, composición ni renderizado.

## Temas técnicos pendientes

- Árbol visual y reconciliación de cambios.
- Layout y restricciones.
- Sistema de estilos y tokens.
- Accesibilidad y navegación por teclado/lector de pantalla.
- Eventos y estado.
- Carga y optimización de recursos.
- Internacionalización.
- Adaptadores de renderizado por plataforma.
- Pruebas visuales y de interacción.

## Principios

Accesibilidad, rendimiento, consistencia, diseño adaptable y separación entre estructura, comportamiento y presentación.
