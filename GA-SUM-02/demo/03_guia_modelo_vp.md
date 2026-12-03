# Modelo en Visual Paradigm

Entrada: `02_requisitos_candidatos.md`. Captura del diagrama: `img/vp_diagrama.png` (Visual Paradigm Community Edition, 2/12/2026). Matriz derivada: `03_matriz_trazabilidad.csv` e `img/vp_matriz.png`.

**Límite del sistema:** "Sistema de Gestión del Restaurante"
**Actores:** Mesero, Cocinero, Cliente

| Caso de uso | Actores | Relación | Viene de |
|---|---|---|---|
| CU-01 Registrar pedido | Mesero | Asociación. Puntos de extensión: Registrar alergias, Recomendar con IA | RF-01 (L4) |
| CU-02 Recomendar con IA | Mesero, Cliente | «extend» de Registrar pedido. Punto de extensión: Registrar alergias | RF-02 (L8, L16) |
| CU-03 Ver pedidos en cocina | Cocinero | Asociación | RF-03 (L6) |
| CU-04 Marcar pedido como listo | Cocinero, Mesero | Asociación (el mesero recibe el aviso) | RF-04 (L10--L14) |
| CU-05 Registrar alergias | Mesero | «extend» de Registrar pedido y «extend» de Recomendar con IA | RF-05 (validación con prototipo) |

- **«extend» Recomendar con IA → Registrar pedido:** la recomendación es opcional; el pedido se puede registrar sin usarla.
- **«extend» Registrar alergias → Registrar pedido:** solo ocurre si el cliente reporta una alergia o restricción.
- **«extend» Registrar alergias → Recomendar con IA:** si hay una alergia registrada, filtra los platos que recomienda la IA (`RF-05`).
- **Cliente** se asocia solo a Recomendar con IA, porque en L16 el administrador pidió que los clientes vean recomendaciones desde la mesa.
- **Fuera del modelo:** ver ventas del día (L16, L18, postergado por el entrevistado).
