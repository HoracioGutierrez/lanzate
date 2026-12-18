# Tareas: C · Operación, contexto y sesión

17/12/2026 · [Spec](spec.md) · [Requisitos](planning/requirements.md). Implementación futura, sin revisión ni aprobación registrada.

|Etapa|Entrega|Depende de|Estado|
|---|---|---|---|
|C1|Ciclo del pedido (06)|B3 y contrato A3|pendiente|
|C2|Inicio recuperable (15–16)|C1|pendiente|
|C3|Atribución de pendientes (17)|C2|pendiente|

## Reglas de cada etapa

- [ ] Antes de empezar coordinar con Arturo y Horacio: `pos-startup-context.tsx`, `pos-page-content.tsx`, formulario y sincronización offline; entregar a E las transiciones ya probadas. Seguir el [flujo de trabajo](../../standards/feature-pipeline.md). Reservar `reviews/plan-review-<n>.md` para revisiones reales.
- [ ] Extraer sólo lo que cambie: reglas puras en `utils/`, coordinación en `hooks/`, estado en contextos actuales, tipos y constantes en sus carpetas, operaciones en `services/`, acceso a datos en `data/`. Imports `@/`, kebab-case, Yup y `actionWrapper`. No nueva cola ni biblioteca de estado.
- [ ] Antes de UI consultar [refactor-log](../../refactor-log.md), reutilizar componentes globales y traducir juntos `messages/es.json` y `messages/en.json`. Consultar guías locales de Next antes de cambiar sus APIs. Revisar [impacto legal](../../legal/06-propuesta-de-cambios-en-la-app.md) al modificar pagos o almacenamiento y registrar sólo si corresponde en la implementación.
- [ ] Primero listar archivos coincidentes y revisar el filtro. Excluir `*.integration.test.*`; nunca ejecutar la suite sin filtro. Usar `bun run test <ruta-unitaria-revisada>` por archivo. `*.dbtest.*` sólo con `TEST_DATABASE_URL` desechable y `bun run test:db <filtro>`; sin base aislada, detener esa prueba. Por etapa: `bunx tsc --noEmit` y `bunx eslint <archivos>` sin errores nuevos. Las suites citadas están en `__tests__/features/`.
- [ ] Usar promesas controladas y almacenamiento en memoria para fallos y respuestas invertidas. Requerir cero pérdidas, duplicados, cruces y reemplazos de ediciones manuales. Si falla una garantía, frenar despliegue, preservar operaciones y pendientes y aplicar la reversión indicada. QA del usuario en entorno de prueba, nunca contra cobros reales.

## Etapa C1: Ciclo del pedido (06)

Estado: pendiente

Depende de: B3 y contrato A3. Requisito R-C1. Archivos de partida: `features/sales/components/checkout-form/pos-checkout-provider.tsx`, `features/sales/components/checkout-form/pos-checkout-form-dialog.tsx`, `features/sales/components/pos-page-content.tsx`.

- [ ] Centralizar cierre temporal, abandono y finalización con protección de A.
- [ ] Aceptación: Volver conserva; iniciar otra venta no hereda datos, referencias ni selecciones.
- [ ] Pruebas: `sales/pos-page-content-store-change.test.tsx`: volver, cancelar cambio, vaciar y éxito anterior tardío.
- [ ] QA manual del usuario: Con cliente y dirección cargados volver y reabrir; luego finalizar y comenzar otra venta: sólo la primera contiene esos datos.
- [ ] Verificar reversión: Retirar abandono rápido y exigir resolución explícita antes de limpiar.

## Etapa C2: Inicio recuperable (15–16)

Estado: pendiente

Depende de: C1. Requisito R-C2. Archivos de partida: `features/sales/context/pos-startup-context.tsx`, `features/sales/context/pos-payment-methods-context.tsx`, `features/sales/hooks/use-pos-selection-sync.ts`, `features/sales/components/pos-branch-selector.tsx`, `features/sales/components/pos-store-selector.tsx`, `features/stores/components/first-store-cta.tsx`.

- [ ] Resolver estados por sección y compartir el comando Reintentar con D.
- [ ] Aceptación: La vista diferencia rechazo, fallo, vacío y falta de red; al recuperar conserva elecciones válidas y actualiza la tienda.
- [ ] Pruebas: `sales/pos-startup-context.test.tsx`, `sales/pos-startup-context.offline.test.tsx` y `sales/pos-payment-methods-context.test.tsx`: caída parcial, lista vacía y selección retirada.
- [ ] QA manual del usuario: Con carrito en sucursal secundaria recuperar red tras cambio de impuesto; comprobar sucursal, líneas y aviso de diferencia.
- [ ] Verificar reversión: Suspender cambios automáticos y reintentar explícitamente sin descartar el borrador.

## Etapa C3: Atribución de pendientes (17)

Estado: pendiente

Depende de: C2. Requisito R-C3. Archivos de partida: `features/sales/utils/get-queue-owner-id.ts`, `features/sales/data/pending-orders-queue.data.ts`, `features/sales/utils/select-sync-candidates.ts`, `features/sales/hooks/use-offline-order-sync.ts`, `features/sales/components/checkout-form/pos-checkout-form-content.tsx`.

- [ ] Controlar operador al cobrar, persistir, listar y elegir pendientes; mantener recuperación del intento.
- [ ] Aceptación: Sin identidad no se anuncia éxito ni se sincronizan registros ajenos o sin atribución.
- [ ] Pruebas: `sales/select-sync-candidates.store-scope.test.ts` y `sales/pos-page-content-offline.test.tsx`: identidad nula, relevo, escritura fallida y recuperación.
- [ ] QA manual del usuario: En dispositivo compartido dejar pendiente A, entrar como B y volver a A; sólo A lo ve y sincroniza una vez.
- [ ] Verificar reversión: Aislar casos inciertos, no habilitar comodines históricos ni detener la cola identificada.
