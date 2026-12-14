# Lección 01 — Vocabulario fundamental

## Objetivo
Aprender a describir requisitos, diseño, comportamiento y conservación de datos con términos concretos. Al finalizar, podrás reformular una solicitud ambigua y explicar por qué la nueva versión es verificable.

## Producto y requisitos

### Requisito
Condición que el sistema debe cumplir. Ejemplo: impedir guardar un registro sin nombre.

### Funcionalidad
Capacidad que el sistema ofrece. Ejemplo: crear y editar registros.

### Alcance
Límite de lo que incluye una tarea. Ejemplo: cambiar un formulario sin modificar la base de datos.

### Restricción
Condición que la solución debe respetar. Ejemplo: conservar la API actual.

### Criterio de aceptación
Condición observable para comprobar que el trabajo está terminado. Ejemplo: después de guardar y recargar, los datos siguen apareciendo.

**Distinción:** la funcionalidad describe una capacidad; el requisito establece condiciones que debe satisfacer; el criterio de aceptación define cómo comprobarla.

## Diseño e interfaz

### Jerarquía visual
Organización de elementos según su importancia percibida. El título puede destacar más que los metadatos.

### Composición
Distribución y relación entre elementos. Ejemplo: agrupar campos relacionados.

### Consistencia
Uso uniforme de patrones y comportamientos en distintas partes del producto.

### Responsive
Adaptación de una interfaz a distintos tamaños y contextos de pantalla.

### Accesibilidad
Diseño que permite el uso por personas con distintas capacidades. Ejemplo: controles operables con teclado y etiquetas adecuadas.

## Comportamiento del software

### Componente
Unidad de interfaz o software con una responsabilidad identificable.

### Estado
Información que puede cambiar y afectar el comportamiento o la representación del sistema. Ejemplo: un formulario en estado «guardando».

### Renderizado
Proceso de producir una representación visible a partir de datos, estado y estructura.

### Evento
Suceso que puede desencadenar una acción. Ejemplo: pulsar «Guardar».

### Persistencia
Conservación de datos más allá de su uso temporal. Ejemplo: el cambio permanece después de cerrar y volver a abrir la aplicación.

**Distinción:** cambiar un estado en memoria no garantiza que el dato se haya guardado de forma persistente.

## Solicitud imprecisa

> Haz que el formulario funcione mejor y se vea más ordenado.

No indica qué significa «mejor», qué debe cambiar ni cómo verificarlo.

## Solicitud precisa

> Reorganiza la composición del formulario para establecer una jerarquía visual más clara. Agrupa los campos relacionados, conserva los estilos actuales y añade validación para los campos obligatorios. No modifiques la lógica de persistencia. Comprueba que los errores se comuniquen junto al campo correspondiente y que el guardado continúe funcionando.

Esta versión define objetivo, acción, restricciones, comportamiento y verificación.

## Vocabulario activo
Practica con estos quince términos: requisito, funcionalidad, alcance, restricción, criterio de aceptación, jerarquía visual, composición, consistencia, responsive, accesibilidad, componente, estado, renderizado, evento y persistencia.

## Comprobación de dominio
1. Explica los términos con palabras propias.
2. Diferencia requisito, funcionalidad y criterio de aceptación.
3. Diferencia estado y persistencia.
4. Reescribe una solicitud ambigua sin cambiar su intención.
5. Añade al menos dos criterios de aceptación verificables.

Continúa con el [ejercicio 01](../ejercicios/01-precisar-solicitudes.md) y registra el resultado en [progreso](../docs/progreso.md).