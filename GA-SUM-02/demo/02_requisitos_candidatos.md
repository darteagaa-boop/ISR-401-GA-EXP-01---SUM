# Requisitos candidatos

Obtenidos de la entrevista (`01_entrevista_anonimizada.pdf`, L = línea) y de la validación con el prototipo (`04_verificacion.md`).

| ID | Requisito candidato | Tipo | Fuente | Caso de uso |
|---|---|---|---|---|
| RF-01 | El mesero debe registrar el pedido de una mesa y enviarlo a cocina desde el sistema. | Funcional | Entrevista L4: "los pedidos se pierden entre el salón y la cocina" | CU-01 Registrar pedido |
| RF-02 | El sistema debe recomendar platos según lo más vendido en la franja horaria. | Funcional | Entrevista L8: "que el sistema recomiende platos"; L16: que los clientes vean las recomendaciones | CU-02 Recomendar platos con IA |
| RF-03 | El cocinero debe ver los pedidos pendientes con su tiempo de espera. | Funcional | Entrevista L6: "no se sabe cuál lleva más tiempo esperando" | CU-03 Ver pedidos en cocina |
| RF-04 | El cocinero debe marcar un pedido como listo y el mesero debe verlo. | Funcional | Entrevista L10–L14 (tácito: en L10 dijo "creo que no", surgió al repreguntar): "la cocina debería avisarles" | CU-04 Marcar pedido como listo |
| RF-05 | El mesero debe registrar alergias o restricciones del cliente en el pedido, y la IA no debe recomendar platos con esos ingredientes. | Funcional | **Descubierto con el prototipo** (validación en vivo) | CU-05 Registrar alergias del cliente |
| RNF-01 | La recomendación de la IA debe mostrar por qué sugiere cada plato. | No funcional (explicabilidad) | Análisis del equipo | CU-02 |

## Fuera de alcance

| Necesidad | Fuente | Decisión |
|---|---|---|
| Ver las ventas del día | Entrevista L16, L18: "puede quedar para después" | Postergada por el entrevistado; no se modela ni se prototipa. |
