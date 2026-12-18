# Requisitos: B · Carrito consistente por cualquier entrada

[Origen y aclaraciones](interview.md) · [Diseño](../spec.md) · [Etapas](../tasks.md)

## Problema y decisiones

`usePosCart` conserva la marca digital y limita unidades. `usePosBarcodeHandler` encola cadenas, incrementa y arma otra línea sin esa marca. `usePosProductSearch` retiene resultados durante la espera. La página selecciona por índice y aplica stock por variante. `usePosCartPricing` avanza la secuencia al enviar, no al editar.

- ✅ Confirmado por el pedido y el plan: P1 07–11. Misma variante, reglas y vigencia para todas las entradas, reutilizando operación e intento de A.
- 💡 Propuesta, no aprobación: Antes de confirmar, indicar que quedan lecturas pendientes y permitir esperar o cancelarlas explícitamente.
- ❓ Abierto: ¿Conviene conservar la consulta al no poder incorporar una variante? Recomendación: conservarla con el motivo, sin elegir otra por cuenta propia.

## Historias y requisitos numerados

Los siguientes son criterios de diseño a revisar, no resultados de QA. Las variantes opcionales se validan sólo si se eligen.

### R-B1 · Alta y cantidad (07)

Como cajero quiero obtener el mismo carrito desde lector o pantalla.

**Criterio observable:** La misma variante conserva límites y datos en todos los canales, incluida caja bloqueada.

### R-B2 · Resultados vigentes (08–09)

Como vendedor quiero que cada lectura valga una vez y Enter elija lo visible.

**Criterio observable:** Dos capturas válidas suman dos; una captura con dos respuestas suma una; ninguna respuesta abandonada modifica la venta.

### R-B3 · Stock y precio (10–11)

Como cajero quiero revisar sólo diferencias de mi venta actual.

**Criterio observable:** Ni éxito ni error antiguos afectan la última revisión aunque coincidan las claves.

## Exclusiones

Cambiar orden de lectura local/remota, definir nuevos descuentos, cambiar deducción de lotes o implementar el ciclo de sesión.
