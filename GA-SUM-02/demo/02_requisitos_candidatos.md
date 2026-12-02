# Requisitos candidatos (RC)

**Entrada:** `01_entrevista_anonimizada.pdf` (L = línea de la entrevista).
**Salida:** esta lista es la entrada del modelo en Visual Paradigm (`03_modelo.vpp`) y del prototipo en Figma Make (`04_prompt1.txt`).

| ID | Requisito candidato | Fuente | Tipo de conocimiento | Actor | Caso de uso |
|---|---|---|---|---|---|
| RC-01 | El mesero debe registrar el pedido de una mesa y enviarlo a cocina desde el sistema. | L2, L4: "los pedidos se pierden entre el salón y la cocina" | Explícito | Mesero | Registrar pedido |
| RC-02 | La cocina debe ver los pedidos pendientes ordenados por tiempo de espera. | L8: "en horas pico no se sabe cuál lleva más tiempo esperando" | Explícito | Cocinero | Ver pedidos en cocina |
| RC-03 | El cocinero debe marcar un pedido como listo y el sistema debe avisar al mesero. | L6: "pierden tiempo yendo a la cocina a preguntar si el pedido ya salió" | Explícito | Cocinero, Mesero | Marcar pedido como listo |
| RC-04 | El sistema debe recomendar platos según lo más vendido en cada franja horaria, al mesero y al cliente desde la mesa. | L10: "que el sistema recomiende platos"; L18: "que el cliente vea las recomendaciones desde la mesa" | Explícito | Mesero, Cliente | Recomendar con IA («extend» de Registrar pedido) |
| RC-05 | El mesero debe registrar las alergias o restricciones del cliente en el pedido; la cocina debe verlas y la IA no debe recomendar platos con esos ingredientes. | L13–L16: "en la hoja no hay dónde anotarlo, y a veces hasta le sugiere un plato que el cliente no puede comer" | **Tácito** (surgió al repreguntar; en L12 dijo "no mucho, lo normal") | Mesero | Registrar alergias («extend» de Registrar pedido y de Recomendar con IA) |

## Fuera de alcance

| Necesidad | Fuente | Decisión |
|---|---|---|
| Ver las ventas del día | L18, L20: "puede quedar para después" | Postergada por el entrevistado; no se modela ni se prototipa. |

## Requisitos nuevos tras la validación

Completar solo si aparecen de verdad al validar el prototipo (ronda 3).

| ID | Requisito candidato | Fuente | Tipo |
|---|---|---|---|
| RC-06 | [completar] | Validación del prototipo, ronda 3 | Descubierto con prototipo |
