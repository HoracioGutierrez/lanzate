# Tareas: B · Carrito consistente por cualquier entrada

17/12/2026 · [Spec](spec.md) · [Requisitos](planning/requirements.md). Implementación futura, sin revisión ni aprobación registrada.

|Etapa|Entrega|Depende de|Estado|
|---|---|---|---|
|B1|Alta y cantidad (07)|A5|pendiente|
|B2|Resultados vigentes (08–09)|B1|pendiente|
|B3|Stock y precio (10–11)|B2|pendiente|

## Reglas de cada etapa

- [ ] Antes de empezar coordinar con Arturo y Horacio: `use-pos-cart.ts`, `use-pos-barcode-handler.ts`, `use-pos-cart-pricing.ts` y el bloque de stock de `pos-page-content.tsx`; A es dueño del cobro. Seguir el [flujo de trabajo](../../standards/feature-pipeline.md). Reservar `reviews/plan-review-<n>.md` para revisiones reales.
- [ ] Extraer sólo lo que cambie: reglas puras en `utils/`, coordinación en `hooks/`, estado en contextos actuales, tipos y constantes en sus carpetas, operaciones en `services/`, acceso a datos en `data/`. Imports `@/`, kebab-case, Yup y `actionWrapper`. No nueva cola ni biblioteca de estado.
- [ ] Antes de UI consultar [refactor-log](../../refactor-log.md), reutilizar componentes globales y traducir juntos `messages/es.json` y `messages/en.json`. Consultar guías locales de Next antes de cambiar sus APIs. Revisar [impacto legal](../../legal/06-propuesta-de-cambios-en-la-app.md) al modificar pagos o almacenamiento y registrar sólo si corresponde en la implementación.
- [ ] Primero listar archivos coincidentes y revisar el filtro. Excluir `*.integration.test.*`; nunca ejecutar la suite sin filtro. Usar `bun run test <ruta-unitaria-revisada>` por archivo. `*.dbtest.*` sólo con `TEST_DATABASE_URL` desechable y `bun run test:db <filtro>`; sin base aislada, detener esa prueba. Por etapa: `bunx tsc --noEmit` y `bunx eslint <archivos>` sin errores nuevos. Las suites citadas están en `__tests__/features/`.
- [ ] Usar promesas controladas y almacenamiento en memoria para fallos y respuestas invertidas. Requerir cero pérdidas, duplicados, cruces y reemplazos de ediciones manuales. Si falla una garantía, frenar despliegue, preservar operaciones y pendientes y aplicar la reversión indicada. QA del usuario en entorno de prueba, nunca contra cobros reales.

## Etapa B1: Alta y cantidad (07)

Estado: pendiente

Depende de: A5. Requisito R-B1. Archivos de partida: `features/sales/hooks/use-pos-cart.ts`, `features/sales/hooks/use-pos-barcode-handler.ts`, `features/sales/components/pos-top-products.tsx`, `features/sales/components/pos-search-results.tsx`, `features/products/actions/get-variant-by-barcode.action.ts`.

- [ ] Normalizar entrada, extraer regla pura y reemplazar alta manual del escáner.
- [ ] Aceptación: La misma variante conserva límites y datos en todos los canales, incluida caja bloqueada.
- [ ] Pruebas: `sales/use-pos-cart.offline.test.tsx` y `sales/use-pos-barcode-handler.offline.test.tsx`: digital repetido, mixto, agotado, estimado y última unidad.
- [ ] QA manual del usuario: Con un digital y un físico probar búsqueda, Top y lector; esperar el mismo límite y pedido de email.
- [ ] Verificar reversión: Desactivar la entrada divergente y mantener agregado manual validado.

## Etapa B2: Resultados vigentes (08–09)

Estado: pendiente

Depende de: B1. Requisito R-B2. Archivos de partida: `features/sales/hooks/use-pos-product-search.ts`, `features/sales/hooks/use-pos-barcode-handler.ts`, `features/sales/components/pos-page-content.tsx`.

- [ ] Propagar identidad e invalidar al cambiar selección, consulta o contexto.
- [ ] Aceptación: Dos capturas válidas suman dos; una captura con dos respuestas suma una; ninguna respuesta abandonada modifica la venta.
- [ ] Pruebas: `sales/use-pos-product-search.test.tsx` y `sales/use-pos-barcode-handler.offline.test.tsx`: invertir respuestas, vaciar y reordenar.
- [ ] QA manual del usuario: Con resultados de pan escribir leche y pulsar Enter en seguida; no debe agregar pan. Escanear dos veces con stock suficiente y esperar dos unidades.
- [ ] Verificar reversión: Retirar selección automática y pedir elección explícita, sin reprocesar capturas.

## Etapa B3: Stock y precio (10–11)

Estado: pendiente

Depende de: B2. Requisito R-B3. Archivos de partida: `features/sales/components/pos-page-content.tsx`, `features/sales/hooks/use-pos-cart-pricing.ts`, `features/sales/hooks/use-pickup-branch-stock.ts`, `features/sales/utils/pos-cart-pricing.utils.ts`.

- [ ] Separar consultas del render y publicar resultados versionados para A y E.
- [ ] Aceptación: Ni éxito ni error antiguos afectan la última revisión aunque coincidan las claves.
- [ ] Pruebas: `sales/pos-screen-pricing.test.ts` más pruebas de hooks con A→B→A, fallo tardío y envío→retiro.
- [ ] QA manual del usuario: Con cuatro unidades pasar de stock cinco a dos, volver y cambiar modalidad; esperar faltante en la segunda sucursal y nunca su tarifa al volver.
- [ ] Verificar reversión: Forzar recálculo explícito de la revisión actual, conservar carrito y no usar cotización anterior.
