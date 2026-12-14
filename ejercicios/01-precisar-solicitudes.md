# Ejercicio 01 — Convertir solicitudes ambiguas en instrucciones técnicas

## Objetivo
Transformar peticiones generales en instrucciones que expresen objetivo, comportamiento esperado, alcance, restricciones y criterios de aceptación. No se evalúa la cantidad de tecnicismos, sino la reducción de ambigüedad.

## Instrucciones
Para cada caso:
1. Identifica expresiones ambiguas.
2. Indica qué información falta.
3. Reformula sin inventar reglas de negocio.
4. Añade criterios de aceptación comprobables.

## Caso A — Formulario

Solicitud inicial:

> Ordena el formulario y haz que guarde bien.

- ¿Qué podría significar «ordenar»?
- Distingue cambios visuales de cambios funcionales.
- Especifica qué debe ocurrir al guardar.
- Indica qué comportamiento debe conservarse.
- Escribe al menos dos criterios de aceptación.

## Caso B — Lista de registros

Solicitud inicial:

> La lista está lenta y a veces no muestra todo. Arréglala.

- Separa lentitud e información incompleta.
- ¿Qué datos necesitas para reproducir cada síntoma?
- No asumas la causa.
- Propón un diagnóstico antes de implementar.
- Define cómo se comprobaría una mejora.

## Caso C — Permisos

Solicitud inicial:

> Oculta las opciones que no deberían usar algunos usuarios.

- Distingue presentación de autorización real.
- Identifica qué regla de acceso falta definir.
- Explica por qué ocultar un botón no protege una operación.
- Formula criterios para la interfaz y la operación protegida.

## Plantilla de respuesta

### Caso [A/B/C]

**Ambigüedades detectadas**
- 

**Información que falta**
- 

**Objetivo**
- 

**Comportamiento esperado**
- 

**Alcance y restricciones**
- 

**Criterios de aceptación**
1.
2.

**Solicitud reformulada**
> Escribe aquí la instrucción completa.

## Autoevaluación

Puntúa cada criterio de 0 a 2:

| Criterio | 0 | 1 | 2 |
|---|---|---|---|
| Claridad del objetivo | No se entiende | Parcial | Concreto |
| Comportamiento esperado | Ausente | Incompleto | Observable |
| Alcance y restricciones | Ausentes | Parciales | Delimitados |
| Criterios de aceptación | Ausentes | Poco verificables | Comprobables |
| Uso del vocabulario | Confuso | Adecuado con imprecisiones | Preciso y natural |

Interpretación orientativa: 8–10, bien estructurada; 5–7, revisar partes; 0–4, reformular. Es una guía, no una medida objetiva.

## Criterio de finalización
El ejercicio se considera aplicado cuando los tres casos están reformulados y puedes explicar qué ambigüedad resolviste. Si una regla de negocio no está definida, declárala pendiente en lugar de inventarla.