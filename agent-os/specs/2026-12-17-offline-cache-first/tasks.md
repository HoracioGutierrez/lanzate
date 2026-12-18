# Tareas: E · Offline Cache First, opción C

17/12/2026 · [Spec](spec.md) · [Requisitos](planning/requirements.md). Implementación futura, sin revisión ni aprobación registrada.

|Etapa|Entrega|Depende de|Estado|
|---|---|---|---|
|E0|Medición y escritores|Línea base antes de activar; A–C validados para piloto|pendiente|
|E1|Catálogo y consultas|E0 y B3; activación tras C3|pendiente|
|E2|Inicio y selección|E1 y C3|pendiente|
|E3|Navegación controlada|E2 como orden de piloto; activación de worker independiente|pendiente|
|E4|Lecturas comerciales|E2, A5 y B3; luego del piloto E3 sin requerir HTML anticipado|pendiente|
|E5|Aceptación integral y reversión|E3 y E4 evaluadas; D opcional no bloquea|pendiente|

## Reglas de cada etapa

- [ ] Antes de empezar coordinar con Arturo y Horacio: `sw-handlers.ts`, `run-offline-preload.ts`, los adaptadores de almacenamiento, contextos de inicio y medios; coordinar cambios de build y revisión de retención. Seguir el [flujo de trabajo](../../standards/feature-pipeline.md). Reservar `reviews/plan-review-<n>.md` para revisiones reales.
- [ ] Extraer sólo lo que cambie: reglas puras en `utils/`, coordinación en `hooks/`, estado en contextos actuales, tipos y constantes en sus carpetas, operaciones en `services/`, acceso a datos en `data/`. Imports `@/`, kebab-case, Yup y `actionWrapper`. No nueva cola ni biblioteca de estado.
- [ ] Antes de UI consultar [refactor-log](../../refactor-log.md), reutilizar componentes globales y traducir juntos `messages/es.json` y `messages/en.json`. Consultar guías locales de Next antes de cambiar sus APIs. Revisar [impacto legal](../../legal/06-propuesta-de-cambios-en-la-app.md) al modificar pagos o almacenamiento y registrar sólo si corresponde en la implementación.
- [ ] Primero listar archivos coincidentes y revisar el filtro. Excluir `*.integration.test.*`; nunca ejecutar la suite sin filtro. Usar `bun run test <ruta-unitaria-revisada>` por archivo. `*.dbtest.*` sólo con `TEST_DATABASE_URL` desechable y `bun run test:db <filtro>`; sin base aislada, detener esa prueba. Por etapa: `bunx tsc --noEmit` y `bunx eslint <archivos>` sin errores nuevos. Las suites citadas están en `__tests__/features/`.
- [ ] Usar promesas controladas y almacenamiento en memoria para fallos y respuestas invertidas. Requerir cero pérdidas, duplicados, cruces y reemplazos de ediciones manuales. Si falla una garantía, frenar despliegue, preservar operaciones y pendientes y aplicar la reversión indicada. QA del usuario en entorno de prueba, nunca contra cobros reales.

## Etapa E0: Medición y escritores

Estado: pendiente

Depende de: Línea base antes de activar; A–C validados para piloto. Requisito R-E0. Archivos de partida: `features/offline/constants/offline.constants.ts`, `features/offline/services/run-offline-preload.ts`, `features/offline/data/offline-snapshots.data.ts`, `features/offline/data/offline-storage.data.ts`, `features/offline/services/write-pos-snapshots.ts`, `features/offline/utils/offline-lifecycle.ts`.

- [ ] Medir línea base y definir reserva de revisión, escritura condicional y compatibilidad antes de cambiar lecturas.
- [ ] Aceptación: La copia válida puede ganar; la red y la revisión más nuevas no retroceden en memoria ni disco.
- [ ] Pruebas: `offline/run-offline-preload.test.ts`, `offline/offline-storage.data.test.ts` y `offline/offline-snapshots.data.test.ts`: memoria, dos escritores, revocación y fallo de cuota.
- [ ] QA manual del usuario: Con dos pestañas demorar precarga anterior, actualizar desde POS y reabrir: persiste versión nueva.
- [ ] Verificar reversión: Dejar red primero y suspender publicaciones incompatibles, manteniendo guardas y formatos previos.

## Etapa E1: Catálogo y consultas

Estado: pendiente

Depende de: E0 y B3; activación tras C3. Requisito R-E1. Archivos de partida: `features/offline/data/catalog-memory.ts`, `features/offline/utils/catalog-change-notifier.ts`, `features/offline/utils/search-offline-catalog.ts`, `features/sales/hooks/use-pos-product-search.ts`, `features/sales/hooks/use-pos-barcode-handler.ts`, `features/sales/hooks/use-pos-top-products.ts`.

- [ ] Separar precarga parcial, búsqueda por clave y lectura por captura. Conservar imágenes actuales.
- [ ] Aceptación: Un acierto local es usable antes de red y una revalidación nunca vuelve a agregar.
- [ ] Pruebas: `offline/catalog-memory.test.ts`, `offline/search-offline-catalog.test.ts`, `sales/use-pos-product-search.offline.test.tsx` y `sales/use-pos-barcode-handler.offline.test.tsx`: página interrumpida y resultados invertidos.
- [ ] QA manual del usuario: Con catálogo guardado y red demorada ejecutar casos 03 y 09; comprobar que selección y cantidad no cambian al responder.
- [ ] Verificar reversión: Volver por recurso a consulta remota con respaldo anterior, sin quitar la última generación válida.

## Etapa E2: Inicio y selección

Estado: pendiente

Depende de: E1 y C3. Requisito R-E2. Archivos de partida: `features/sales/context/pos-startup-context.tsx`, `features/sales/hooks/use-pos-selection-sync.ts`, `features/offline/services/read-pos-snapshots.ts`, `features/offline/components/offline-bootstrap.tsx`, `features/offline/services/revalidate-offline-access.ts`.

- [ ] Iniciar ambas lecturas y aplicar estados de C2 por sección.
- [ ] Aceptación: Sólo la misma identidad y selección vigente reciben actualización sin descartar carrito.
- [ ] Pruebas: `sales/pos-startup-context.offline.test.tsx`, `offline/pos-snapshots.test.ts` y `offline/revalidate-offline-access.test.ts`: identidad, logout y vacío confirmado.
- [ ] QA manual del usuario: Con dos tiendas y copia de una repetir casos 05–07; verificar selección explícita y ajuste vigente.
- [ ] Verificar reversión: Restaurar orden red→respaldo en inicio y cambios de tienda; conservar invalidaciones de acceso.

## Etapa E3: Navegación controlada

Estado: pendiente

Depende de: E2 como orden de piloto; activación de worker independiente. Requisito R-E3. Archivos de partida: `features/offline/sw/sw-handlers.ts`, `features/offline/utils/sw-routing.ts`, `features/offline/constants/offline.constants.ts`, `features/layout/components/private-shell.tsx`, `app/[locale]/(private)/new-sale/page.tsx`.

- [ ] Aplicar política por ruta en fuentes del worker y señal de procedencia; no editar artefacto generado.
- [ ] Aceptación: Sólo navegación permitida con contexto comprobable sirve copia anticipada; sin evidencia no hay HTML privado anticipado.
- [ ] Pruebas: `offline/sw-handlers.test.ts` y `offline/sw-routing.test.ts`: redirects, RSC, build, propietario, idioma, generación y caída de red.
- [ ] QA manual del usuario: Repetir casos 01–04 con y sin control, navegación interna y relevo de operador; comprobar que no se recarga la venta.
- [ ] Verificar reversión: Desactivar anticipación de documentos en navegación siguiente sin borrar cachés ni interrumpir trabajo.

## Etapa E4: Lecturas comerciales

Estado: pendiente

Depende de: E2, A5 y B3; luego del piloto E3 sin requerir HTML anticipado. Requisito R-E4. Archivos de partida: `features/sales/context/pos-payment-methods-context.tsx`, `features/sales/hooks/use-pos-cart-pricing.ts`, `features/sales/hooks/use-pos-sale-number.ts`, `features/sales/hooks/use-pos-last-orders.ts`, `features/cash-registers/hooks/use-my-cash-shift.ts`.

- [ ] Integrar copias por sucursal y semilla de turno; usar contratos A–C sin tocar mutaciones.
- [ ] Aceptación: Al actualizar se revisa la diferencia y sólo el servidor confirma orden o pago externo.
- [ ] Pruebas: `sales/pos-payment-methods-context.offline.test.tsx`, `sales/pos-payment-methods-real-startup.test.tsx`, `sales/pos-screen-pricing.test.ts`: lista vacía, semilla tardía, cierre local y recargo cambiado.
- [ ] QA manual del usuario: Con turno local y promociones repetir casos 08 y 11–16: ningún pago ni turno confirmado por la copia.
- [ ] Verificar reversión: Retirar presentación anticipada de medios y precios, mantener reglas de caja, borrador y sincronizador.

## Etapa E5: Aceptación integral y reversión

Estado: pendiente

Depende de: E3 y E4 evaluadas; D opcional no bloquea. Requisito R-E5. Archivos de partida: `features/offline/sw/sw-handlers.ts`, `features/sales/context/pos-startup-context.tsx`, `features/sales/hooks/use-offline-order-sync.ts`.

- [ ] Comparar mediciones contra E0, registrar excepciones y detener ante cualquier falla de integridad. No cambiar reglas de venta.
- [ ] Aceptación: Matriz completa sin pérdidas ni cruces, mejora en caliente y sin espera serial en frío.
- [ ] Pruebas: Repetir suites revisadas de E0–E4 y `sales/pos-page-content-offline.test.tsx` con ambas estrategias, corte tras commit y escritura fallida.
- [ ] QA manual del usuario: En entorno de prueba ejecutar los 19 casos y extras del spec, registrar resultados antes y después sin datos personales.
- [ ] Verificar reversión: Desactivar E4, E3, E2 y E1 por separado; mantener compatibilidad E0 y comprobar que pendientes se sincronizan exactamente una vez.
