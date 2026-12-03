# Verificación del prototipo

Revisión del equipo sobre lo que generó Figma Make (plan educativo, 2 de diciembre de 2026) frente a los requisitos de `02_requisitos_candidatos.md`.

| Requisito | ¿El prototipo lo cumple? (v1) | Observación | ¿Corregido en v2? |
|---|---|---|---|
| RF-01 Registrar pedido | Sí | Permite elegir mesa en cuadrícula (libre/ocupada), añadir platos ecuatorianos con precios, calcular total dinámico y enviar a cocina. | [x] Mantenido |
| RF-02 Recomendar platos con IA | Sí | Muestra panel "Recomendado por IA" con platos más vendidos de la franja horaria (12:00--14:00) y botones rápidos para agregarlos. | [x] Mantenido y filtrado por alergias |
| RF-03 Ver pedidos en cocina | Sí | Lista la cola de pedidos pendientes con sus platos y minutos de espera (actualizando el contador al completar pedidos). | [x] Mantenido (con alerta de alergia en rojo) |
| RF-04 Marcar pedido como listo | Parcial | En v1 el cocinero podía marcar "Marcar como listo" y el pedido salía de la cola, pero al mesero no le aparecía ningún aviso visible en la pantalla de mesas. | [x] Sí: v2 muestra tarjeta verde "Pedido listo" por mesa con opción OK |
| RF-05 Registrar alergias | No existía en v1 | Descubierto durante la validación: la IA recomendaba Ceviche de camarón sin preguntar alergias del cliente. | [x] Parcial: v2 filtra el panel de IA y muestra alergia en rojo en cocina, pero no bloquea agregar el plato restringido desde el menú manual |

## Errores o limitaciones de la IA observados

- **Elementos inventados sin requisito:** en v1 la IA añadió el saludo fijo `"Hola, Camila"`, un ícono de campana de notificaciones sin flujo conectado y una tarjeta de `"Espera promedio"` no solicitados (el saludo se eliminó en v2).
- **Defecto visual persistente:** los encabezados superiores (`SALÓN PRINCIPAL`, `EN TIEMPO REAL`) se solapan parcialmente con la muesca superior del marco móvil; pese a pedir mayor margen en `04_prompt2.txt`, el solapamiento persistió en la pantalla de mesas.
- **Brecha funcional de seguridad en v2:** al activar `Alergia: Mariscos`, la IA sí excluyó el Ceviche de camarón del panel de recomendaciones y lo marcó con la etiqueta `Restricción` (con un error de concordancia: `"Se ocultaron 1 plato no compatibles"`), pero dejó habilitado el botón `+`, permitiendo enviar un pedido con Ceviche de camarón a cocina pese a la alergia marcada.

## Requisito no funcional pendiente

- **RNF-01 Recomendación explicable:** validado solo de forma parcial. En v1 el panel de IA mostró una nota general estática (*"Seco de chivo y ceviche lideran las ventas entre 12:00 y 14:00"*), pero no explica de forma dinámica el motivo específico de cada plato sugerido. Queda como trabajo pendiente para la siguiente iteración.

## Conclusión

Figma Make aceleró la obtención de un prototipo interactivo navegable en minutos y permitió descubrir el requisito crítico de alergias (`RF-05`) y la omisión del aviso al mesero (`RF-04`). Sin embargo, la verificación manual evidenció elementos inventados, fallos de maquetación y una brecha de validación de alergias que confirman que la salida de la IA siempre requiere revisión humana.
