# Modelo de funciones y módulos — integración del lenguaje

**Estado:** documento de integración de propuestas. No declara implementación.

## Modelo conceptual

MESSI separa tres niveles:

1. **Proyecto:** conjunto de archivos, configuración y dependencias.
2. **Módulo:** unidad de compilación identificada por un archivo fuente.
3. **Función:** unidad invocable declarada dentro de un módulo.

Una aplicación puede distribuir su lógica en varios módulos. El módulo de entrada conecta esos módulos y declara la estructura principal de la aplicación mediante `cancha`.

## Flujo de compilación propuesto

1. Leer el manifiesto del proyecto.
2. Encontrar el módulo de entrada.
3. Tokenizar cada archivo fuente.
4. Analizar declaraciones e importaciones.
5. Construir y validar el grafo de módulos.
6. Registrar símbolos y miembros exportados.
7. Comprobar firmas, tipos y retornos.
8. Construir una representación intermedia.
9. Generar artefactos para la plataforma seleccionada.

El orden es una propuesta arquitectónica; los detalles del compilador se definirán en su propia especificación.

## Ejemplo conceptual de proyecto

```text
portal/
  messi.project
  src/
    principal.messi
    matematica.messi
    usuarios/
      validacion.messi
  assets/
  tests/
```

El nombre y la ubicación del manifiesto deben mantenerse consistentes con `project-format.md` antes de convertir este árbol en estándar.

## Ejemplo de composición

```messi
// matematica.messi
exportar funcion calcular(precio: Numero, unidades: Entero) -> Numero {
    retornar precio * unidades
}

// principal.messi
usar calcular desde "./matematica"

cancha "Tienda" {
    pagina "Resumen" {
        titulo {
            texto: "Total"
        }
    }
}

dato total = calcular(99.5, 2)
```

El ejemplo ilustra la relación entre módulos, funciones y aplicación. No es código ejecutable hasta que la gramática, el modelo de inicialización y el compilador estén implementados.

## Decisiones aún no cerradas

- Si `cancha` debe vivir exclusivamente en el módulo de entrada.
- Si los módulos pueden declarar más de una cancha.
- Cómo se conectan los resultados de lógica con propiedades visuales.
- Si los imports pueden aparecer solo al principio del archivo.
- Si se admiten funciones anidadas.
- Cómo se propagan errores entre módulos.
- Cómo se versionan las APIs públicas de paquetes.

## Regla de compatibilidad

Los nombres exportados y sus firmas forman parte de la API pública. Cambiar o eliminar un miembro exportado puede romper proyectos dependientes y debe registrarse como cambio incompatible.
