# Módulos e importaciones de MESSI — propuesta técnica 0.1

**Estado:** propuesta de arquitectura. No es una característica implementada ni una decisión confirmada.

## Propósito

Un módulo agrupa código relacionado y ofrece una interfaz explícita a otros archivos. La propuesta sigue la decisión 024 de organizar proyectos con módulos e importaciones.

## Unidad de módulo

- Cada archivo fuente MESSI constituye un módulo.
- La ruta del archivo determina su identidad dentro del proyecto.
- El nombre del módulo se deriva de su ruta, salvo que el manifiesto permita un alias.
- Un módulo se analiza una sola vez por compilación y se reutiliza su resultado.
- La importación no debe ejecutar repetidamente las declaraciones del módulo.

## Sintaxis propuesta

Se propone `exportar` para declarar miembros públicos y `usar` para importarlos.

Archivo `matematica.messi`:

```messi
exportar funcion sumar(a: Numero, b: Numero) -> Numero {
    retornar a + b
}

funcion auxiliar() -> Vacio {
    // Solo disponible dentro de este módulo.
}
```

Archivo `principal.messi`:

```messi
usar sumar desde "./matematica"

dato total = sumar(10, 5)
```

Importación de varios miembros:

```messi
usar { sumar, restar } desde "./matematica"
```

Alias propuesto:

```messi
usar sumar como agregar desde "./matematica"
```

Estas formas son candidatas y deben validarse con el parser.

## Reglas de resolución propuestas

1. Las rutas relativas se resuelven desde el archivo que contiene la importación.
2. Las rutas deben permanecer dentro del proyecto, salvo dependencias declaradas.
3. La extensión fuente predeterminada es `.messi`.
4. No se permiten rutas ambiguas que dependan del directorio de trabajo de la terminal.
5. La resolución distingue mayúsculas y minúsculas para que el mismo proyecto se comporte igual en Windows, Linux y macOS.
6. Una importación inexistente produce un diagnóstico con la ruta solicitada y el archivo importador.
7. Una importación circular se detecta; el primer perfil puede rechazar ciclos para simplificar la inicialización.
8. Los paquetes externos se resuelven mediante el manifiesto y el administrador de paquetes, no mediante rutas arbitrarias.

## Visibilidad

- Los miembros exportados forman la API pública del módulo.
- Los miembros no exportados son privados al módulo.
- Importar un módulo no debe exponer automáticamente todos sus miembros.
- Los nombres importados pueden tener alias locales.
- Colisiones de nombres importados generan error, salvo que se resuelvan mediante alias explícitos.

## Grafo de dependencias

El compilador construye un grafo dirigido de módulos. Cada arista representa una importación. El grafo permite detectar archivos ausentes, ciclos, dependencias no usadas y orden de compilación.

## Seguridad

- Las importaciones locales no pueden escapar del directorio del proyecto mediante rutas relativas.
- Los paquetes externos deben estar declarados y fijados a versiones verificables.
- El código importado se considera código ejecutable del proyecto; no se debe tratar como confiable solo por estar en el Hub.
- La descarga y ejecución de dependencias requieren verificación de integridad y política de permisos.

## Pendientes

- Confirmar la sintaxis final de `usar`, `exportar` y `como`.
- Definir imports de módulos completos frente a imports de miembros.
- Definir reexportaciones y namespaces.
- Definir resolución de paquetes y versiones en el manifiesto.
- Decidir si los ciclos se rechazan siempre o se admiten bajo reglas de inicialización.
- Definir compilación incremental y caché.

## Criterio de aceptación

La especificación debe incluir pruebas de ruta válida/inválida, alias, colisiones, exportaciones privadas, importación circular, diferencias de mayúsculas y dependencias externas.
