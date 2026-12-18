# Requisitos: A · Integridad del cobro y registro único

[Origen y aclaraciones](interview.md) · [Diseño](../spec.md) · [Etapas](../tasks.md)

## Problema y decisiones

`MpDynamicQrBlock` informa aprobación y llama `onClearCart`; `CheckoutSingleStep` la pasa hasta `PosPageContentInner`, donde sólo vacía líneas. En `PosCheckoutFormContent` se propaga el pago a todas las filas MP, se crea `clientReferenceId` al montar y se espera `enqueuePendingOrder` antes de limpiar. `createPosOrderService` ya busca por tienda y referencia. No hay duplicación demostrada.

- ✅ Confirmado por el pedido y el plan: Conservar el cobro, las elecciones y la identidad de cada intento hasta resolverlo. Primero P0 01–04, con 05 junto a 01; después 12–14.
- 💡 Propuesta, no aprobación: Si no se puede distinguir qué fila recibió un QR, permitir sólo un QR en curso hasta resolverlo.
- ❓ Abierto: ¿Debe admitirse más de un QR simultáneo por venta? No activar esa posibilidad sin conciliación individual.

## Historias y requisitos numerados

Los siguientes son criterios de diseño a revisar, no resultados de QA. Las variantes opcionales se validan sólo si se eligen.

### R-A1 · QR recuperable (01, 05)

Como cajero quiero terminar el pedido sin cobrar otra vez.

**Criterio observable:** Sólo la fila correspondiente recibe la referencia; no se pierde el detalle al salir.

### R-A2 · Propuesta automática (02)

Como vendedor quiero cambiar pagos durante la actualización.

**Criterio observable:** Ni una propuesta vieja ni una respuesta de otra apertura pisan el reparto vigente.

### R-A3 · Intento estable (03)

Como operador quiero retomar el mismo intento si se corta la conexión.

**Criterio observable:** Un resultado perdido se resuelve una vez y la siguiente venta usa otro ID.

### R-A4 · Cobertura neta (04)

Como cajero quiero ver el faltante correcto antes de cobrar.

**Criterio observable:** Pantalla y servidor coinciden en centavos, incluido vuelto y seña.

### R-A5 · Confirmación vigente (12–14)

Como vendedor quiero que el resumen refleje lo que efectivamente registro.

**Criterio observable:** El mismo motivo bloquea todos los accesos y pagar después no muestra cobro.

## Exclusiones

Cambiar proveedor MP, devolver dinero automáticamente, crear cola paralela, modificar el historial o invertir lecturas. No prometer recuperación tras borrar almacenamiento.
