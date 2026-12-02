# Requisitos candidatos

Obtenidos de la entrevista (`01_entrevista_anonimizada.pdf`) y de la validación con el prototipo (`04_verificacion.md`).

| ID | Requisito candidato | Tipo | Fuente | Caso de uso |
|---|---|---|---|---|
| RF-01 | El mesero debe registrar el pedido de una mesa y enviarlo a cocina desde el sistema. | Funcional | Entrevista: "los pedidos se pierden entre el salón y la cocina" | CU-01 Registrar pedido |
| RF-02 | El sistema debe recomendar platos según lo más vendido en la franja horaria. | Funcional | Entrevista: "que el sistema recomiende platos para vender más" | CU-02 Recomendar platos con IA |
| RF-03 | El cocinero debe ver los pedidos pendientes con su tiempo de espera. | Funcional | Entrevista: "los meseros pierden tiempo preguntando" | CU-03 Ver pedidos en cocina |
| RF-04 | El cocinero debe marcar un pedido como listo y el mesero debe verlo. | Funcional | Entrevista: "si un pedido ya está listo" | CU-04 Marcar pedido como listo |
| RF-05 | El mesero debe registrar alergias o restricciones del cliente en el pedido, y la IA no debe recomendar platos con esos ingredientes. | Funcional | **Descubierto con el prototipo** (validación en vivo) | CU-05 Registrar alergias del cliente |
| RNF-01 | La recomendación de la IA debe mostrar por qué sugiere cada plato. | No funcional (explicabilidad) | Análisis del equipo | CU-02 |
