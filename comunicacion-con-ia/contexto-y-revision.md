# Proporcionar contexto y revisar resultados

## Contexto necesario
El contexto incluye propósito del sistema, ubicación del cambio, comportamiento actual, modelo de dominio, decisiones previas, restricciones y evidencia.

Una IA puede producir una solución plausible y equivocarse si desconoce una regla de negocio o una decisión anterior.

## Hechos, hipótesis y decisiones

| Tipo | Ejemplo | Forma de expresarlo |
|---|---|---|
| Hecho | El botón no aparece en móvil. | «He comprobado que…» |
| Hipótesis | Un contenedor podría ocultarlo. | «Una posible causa es…; no está verificada». |
| Decisión | El guardado seguirá siendo explícito. | «La decisión acordada es…» |
| Pendiente | No se definió el modo sin conexión. | «Esta decisión sigue pendiente». |

No conviertas una hipótesis en requisito sin verificarla.

## Contexto suficiente
- Insuficiente: obliga a inventar detalles.
- Excesivo: oculta lo importante entre información irrelevante.
- Adecuado: contiene lo que puede cambiar el análisis o la implementación.

Antes de una tarea compleja, pide a la IA que resuma qué entiende, qué restricciones ve, qué supuestos hace y qué información falta.

## Revisar los resultados
La respuesta de una IA no demuestra que la implementación sea correcta. Revisa:

1. **Alcance:** ¿se modificó solo lo necesario?
2. **Comportamiento:** ¿se cumplen los criterios de aceptación?
3. **Arquitectura:** ¿se respetan responsabilidades y patrones existentes?
4. **Datos y seguridad:** ¿se mantienen integridad, permisos y protección de información?
5. **Calidad:** ¿se ejecutaron pruebas y se buscaron regresiones?

## Solicitud de revisión

> Revisa el cambio contra el objetivo y los criterios de aceptación. Busca errores funcionales, regresiones, problemas de seguridad, inconsistencias con la arquitectura y cambios fuera de alcance. Distingue hallazgos confirmados de riesgos hipotéticos. Para cada hallazgo indica gravedad, evidencia e impacto. No modifiques el código durante esta revisión.

## Cierre
Una tarea debe tener criterios comprobados, pruebas relevantes ejecutadas o limitaciones documentadas, riesgos pendientes identificados y cambios dentro del alcance. «Ya está implementado» no sustituye esta verificación.

Nunca incluyas contraseñas, tokens, claves privadas ni datos personales innecesarios en el contexto.