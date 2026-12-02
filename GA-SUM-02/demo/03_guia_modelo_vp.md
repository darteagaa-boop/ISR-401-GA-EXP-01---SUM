# Modelo en Visual Paradigm

Entrada: `02_requisitos_candidatos.md`. Archivo: `03_modelo.vpp`. Captura: `img/vp_diagrama.png`.

**Límite del sistema:** "Sistema de Gestión del Restaurante"
**Actores:** Mesero, Cocinero, Cliente

| Caso de uso | Actores | Relación | Viene de |
|---|---|---|---|
| Registrar pedido | Mesero | Asociación. Puntos de extensión: Registrar alergias, Recomendar con IA | RC-01 |
| Recomendar con IA | Mesero, Cliente | «extend» de Registrar pedido. Punto de extensión: Registrar alergias | RC-04 |
| Registrar alergias | Mesero | «extend» de Registrar pedido y «extend» de Recomendar con IA | RC-05 |
| Ver pedidos en cocina | Cocinero | Asociación | RC-02 |
| Marcar pedido como listo | Cocinero, Mesero | Asociación (el mesero recibe el aviso) | RC-03 |

- **«extend» Recomendar con IA → Registrar pedido:** la recomendación es opcional; el pedido se registra sin usarla.
- **«extend» Registrar alergias → Registrar pedido:** solo ocurre si el cliente tiene una alergia.
- **«extend» Registrar alergias → Recomendar con IA:** si hay una alergia registrada, cambia lo que la IA recomienda (RC-05, L16).
- **Cliente** se asocia solo a Recomendar con IA, porque en L18 el administrador pidió que el cliente vea las recomendaciones desde la mesa.
- **Fuera del modelo:** ver ventas del día (L18, postergado).
