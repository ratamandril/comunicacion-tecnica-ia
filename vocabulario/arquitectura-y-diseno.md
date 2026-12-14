# Arquitectura y diseño de software

## Arquitectura de software (software architecture)
Organización fundamental de un sistema, sus elementos, relaciones y principios de evolución. No equivale a la estructura de carpetas.

## Componente (component)
Unidad identificable que encapsula una responsabilidad y expone una forma de interacción. El significado varía según el contexto.

## Módulo (module)
Unidad de organización de código con responsabilidades relacionadas y una interfaz. Puede coincidir con un componente en ciertos entornos, pero no siempre.

## Abstracción (abstraction)
Representación que conserva aspectos relevantes y oculta detalles innecesarios en determinado nivel. Una abstracción innecesaria puede aumentar la complejidad.

## Encapsulamiento (encapsulation)
Agrupación de datos y comportamiento con control sobre el acceso o la modificación del estado interno.

## Cohesión (cohesion)
Grado en que las responsabilidades de una unidad están relacionadas. Una cohesión alta suele facilitar comprensión y mantenimiento.

## Acoplamiento (coupling)
Grado de dependencia entre unidades. Un acoplamiento alto puede hacer que un cambio se propague a partes no relacionadas. Cohesión observa relaciones internas; acoplamiento, relaciones entre unidades.

## Interfaz y contrato (interface and contract)
La interfaz define cómo interactúa una unidad con otra. El contrato especifica condiciones, entradas, salidas y garantías de esa interacción.

## Patrón de diseño (design pattern)
Solución general reutilizable para un problema recurrente. No es código para copiar sin analizar; aplicarlo donde no hace falta puede complicar el sistema.

## Trade-off (compromiso técnico)
Situación en la que mejorar una característica implica aceptar un coste o limitación en otra. Ejemplo: elegir una solución más simple y menos flexible para reducir complejidad inicial.