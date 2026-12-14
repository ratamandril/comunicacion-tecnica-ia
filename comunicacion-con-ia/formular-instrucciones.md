# Formular instrucciones técnicas

## Estructura recomendada
1. **Contexto:** proyecto, módulo o flujo donde ocurre el trabajo.
2. **Objetivo:** qué resultado se busca y por qué.
3. **Situación actual:** qué sucede hoy.
4. **Comportamiento esperado:** qué debería suceder.
5. **Alcance:** qué partes se pueden modificar.
6. **Restricciones:** decisiones y compatibilidades que deben respetarse.
7. **Criterios de aceptación:** cómo se comprobará que está terminado.

No todas las tareas necesitan los siete apartados. En un cambio pequeño pueden bastar objetivo, contexto y condición de aceptación.

## Solicitud ambigua

> Haz que el formulario funcione mejor y se vea más ordenado.

«Mejor» no define un resultado; «ordenado» puede referirse a diseño, validación o código. Tampoco indica qué debe conservarse ni cómo comprobar el resultado.

## Solicitud precisa

> En el formulario de creación de productos, reorganiza visualmente los campos en grupos relacionados para que el orden de lectura sea más claro. Conserva los campos, sus reglas de validación y el mecanismo actual de guardado. No modifiques el esquema de datos. El cambio estará terminado cuando los campos estén agrupados coherentemente, los errores se muestren junto al campo correspondiente y la creación siga guardando los mismos datos.

## Verbos técnicos útiles

| Verbo | Uso |
|---|---|
| Analizar | Examinar antes de proponer cambios. |
| Identificar | Localizar elementos, causas o dependencias. |
| Delimitar | Establecer límites. |
| Especificar | Describir condiciones con precisión. |
| Implementar | Construir el comportamiento solicitado. |
| Refactorizar | Mejorar estructura sin cambiar comportamiento previsto. |
| Preservar | Mantener una decisión o comportamiento existente. |
| Aislar | Separar un problema para estudiarlo. |
| Validar | Comprobar que se satisface una necesidad. |
| Verificar | Comprobar el cumplimiento de una especificación. |
| Reproducir | Ejecutar pasos para observar un defecto. |
| Comparar | Evaluar alternativas bajo criterios comunes. |

## Cuándo pedir primero un análisis

Si desconoces la causa o no sabes qué solución conviene, pide primero:

> Analiza el comportamiento actual, identifica posibles causas y dependencias, y presenta alternativas con ventajas, riesgos y efectos sobre el sistema. No modifiques archivos todavía.

Esto separa diagnóstico e implementación.