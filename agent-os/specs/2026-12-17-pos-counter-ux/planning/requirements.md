# Requisitos: D · Venta rápida en mostrador

[Origen y aclaraciones](interview.md) · [Diseño](../spec.md) · [Etapas](../tasks.md)

## Problema y decisiones

`PosToolbar` sólo habilita vaciar. `PosPageContentInner` monta dos búsquedas y mezcla umbrales de 768 y 1024 px. `usePosLastOrders` conserva filas en error; `MpPaymentsSection` oculta la sección al fallar. Son recorridos de código, no pruebas táctiles.

- ✅ Confirmado por el pedido y el plan: Apartado 4 del informe: simplificar acciones, teclado, navegación y posventa sin duplicar las reglas de A–C. Las etiquetas de UX son locales.
- 💡 Propuesta, no aprobación: Evaluar por separado Deshacer, Ver carrito y Ver/imprimir. No condicionar lecturas rápidas a esas opciones.
- ❓ Abierto: ¿Conviene mostrar los tres accesos opcionales en el mostrador real? Validarlos con cajeros antes de habilitarlos; no son requisitos para activar E.

## Historias y requisitos numerados

Los siguientes son criterios de diseño a revisar, no resultados de QA. Las variantes opcionales se validan sólo si se eligen.

### R-D1 · Herramientas y apertura

Como vendedor quiero herramientas disponibles sin pasos inútiles.

**Criterio observable:** Cliente conserva valores, controles inactivos no ocupan espacio y C coincide con el botón.

### R-D2 · Foco y navegación adaptable

Como cajero quiero operar con toque o teclado sin seleccionar otro producto.

**Criterio observable:** Un único buscador y una sola alta; historial accesible con toque en tableta.

### R-D3 · Actividad y éxito

Como vendedor quiero consultar la tienda correcta y seguir vendiendo.

**Criterio observable:** Un fallo no muestra datos de otra tienda y el panel se recupera sin remontar.

## Exclusiones

Construir descuentos, ventas en espera, agenda de clientes o un sistema de impresión; cambiar reglas de negocio o guardar historial offline.
