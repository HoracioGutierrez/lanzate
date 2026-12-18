# Tareas: D · Venta rápida en mostrador

17/12/2026 · [Spec](spec.md) · [Requisitos](planning/requirements.md). Implementación futura, sin revisión ni aprobación registrada.

|Etapa|Entrega|Depende de|Estado|
|---|---|---|---|
|D1|Herramientas y apertura|C3|pendiente|
|D2|Foco y navegación adaptable|D1|pendiente|
|D3|Actividad y éxito|D2|pendiente|

## Reglas de cada etapa

- [ ] Antes de empezar coordinar con Arturo y Horacio: `pos-page-content.tsx`, barra, diálogos y traducciones compartidas. No modificar el hook de teclado global sin comprobar los demás consumidores. Seguir el [flujo de trabajo](../../standards/feature-pipeline.md). Reservar `reviews/plan-review-<n>.md` para revisiones reales.
- [ ] Extraer sólo lo que cambie: reglas puras en `utils/`, coordinación en `hooks/`, estado en contextos actuales, tipos y constantes en sus carpetas, operaciones en `services/`, acceso a datos en `data/`. Imports `@/`, kebab-case, Yup y `actionWrapper`. No nueva cola ni biblioteca de estado.
- [ ] Antes de UI consultar [refactor-log](../../refactor-log.md), reutilizar componentes globales y traducir juntos `messages/es.json` y `messages/en.json`. Consultar guías locales de Next antes de cambiar sus APIs. Revisar [impacto legal](../../legal/06-propuesta-de-cambios-en-la-app.md) al modificar pagos o almacenamiento y registrar sólo si corresponde en la implementación.
- [ ] Primero listar archivos coincidentes y revisar el filtro. Excluir `*.integration.test.*`; nunca ejecutar la suite sin filtro. Usar `bun run test <ruta-unitaria-revisada>` por archivo. `*.dbtest.*` sólo con `TEST_DATABASE_URL` desechable y `bun run test:db <filtro>`; sin base aislada, detener esa prueba. Por etapa: `bunx tsc --noEmit` y `bunx eslint <archivos>` sin errores nuevos. Las suites citadas están en `__tests__/features/`.
- [ ] Usar promesas controladas y almacenamiento en memoria para fallos y respuestas invertidas. Requerir cero pérdidas, duplicados, cruces y reemplazos de ediciones manuales. Si falla una garantía, frenar despliegue, preservar operaciones y pendientes y aplicar la reversión indicada. QA del usuario en entorno de prueba, nunca contra cobros reales.

## Etapa D1: Herramientas y apertura

Estado: pendiente

Depende de: C3. Requisito R-D1. Archivos de partida: `features/sales/components/pos-toolbar.tsx`, `features/sales/components/pos-checkout-footer.tsx`, `features/sales/components/pos-store-selector.tsx`, `features/sales/utils/resolve-branch-fulfillment-options.ts`, `features/sales/components/checkout-form/item-suffixes/customer-item.tsx`.

- [ ] Delegar acciones en A–C; evaluar por separado Deshacer.
- [ ] Aceptación: Cliente conserva valores, controles inactivos no ocupan espacio y C coincide con el botón.
- [ ] Pruebas: `sales/pos-page-content-shortcuts.test.tsx` y `sales/pos-page-content-store-change.test.tsx`: cesta vacía, mínimo, pago previo y misma tienda.
- [ ] QA manual del usuario: Con envío predeterminado editar cliente, reelegir tienda y abrir con C; conservar datos y modalidad. Probar vaciar con y sin pago.
- [ ] Verificar reversión: Retirar accesos nuevos; conservar bloqueo de vaciado y validación común.

## Etapa D2: Foco y navegación adaptable

Estado: pendiente

Depende de: D1. Requisito R-D2. Archivos de partida: `features/sales/components/pos-page-content.tsx`, `features/sales/components/pos-search-bar.tsx`, `features/sales/components/pos-search-results.tsx`, `features/sales/components/pos-header.tsx`, `features/global/hooks/use-keyboard-shortcuts.ts`.

- [ ] Unificar montaje, foco y prioridades de teclado. Evaluar Ver carrito por separado.
- [ ] Aceptación: Un único buscador y una sola alta; historial accesible con toque en tableta.
- [ ] Pruebas: `sales/pos-page-content-shortcuts.test.tsx` y `sales/pos-page-content-lazy-mount.test.tsx`: modal activo y cambio de ancho.
- [ ] QA manual del usuario: Con tableta a 900 px buscar y agregar por toque, abrir historial y usar Escape; volver a la búsqueda sin alta adicional.
- [ ] Verificar reversión: Retirar accesos opcionales conservando un solo juego de listeners y salida táctil.

## Etapa D3: Actividad y éxito

Estado: pendiente

Depende de: D2. Requisito R-D3. Archivos de partida: `features/sales/hooks/use-pos-last-orders.ts`, `features/sales/hooks/use-pos-last-orders-drawer.ts`, `features/sales/components/pos-last-orders-drawer.tsx`, `features/sales/components/checkout-success-overlay.tsx`, `app/[locale]/(print)/stores/[subdomain]/orders/[orderId]/print/page.tsx`.

- [ ] Aislar filas y errores; evaluar enlace a comprobante sólo con orden definitiva.
- [ ] Aceptación: Un fallo no muestra datos de otra tienda y el panel se recupera sin remontar.
- [ ] Pruebas: Ampliar `sales/pos-page-content-sale-event.test.tsx` y probar hooks con error en B y respuesta tardía de A.
- [ ] QA manual del usuario: Con dos tiendas cambiar de A a B sin red, recuperar MP, completar venta y pulsar Enter: sólo B y siguiente pedido vacío.
- [ ] Verificar reversión: Ocultar enlace opcional y refrescar bajo demanda; nunca restaurar filas de otro ámbito.
