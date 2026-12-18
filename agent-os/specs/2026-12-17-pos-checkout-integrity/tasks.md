# Tareas: A · Integridad del cobro y registro único

17/12/2026 · [Spec](spec.md) · [Requisitos](planning/requirements.md). Implementación futura, sin revisión ni aprobación registrada.

|Etapa|Entrega|Depende de|Estado|
|---|---|---|---|
|A1|QR recuperable (01, 05)|Sin etapa previa|pendiente|
|A2|Propuesta automática (02)|A1|pendiente|
|A3|Intento estable (03)|A2|pendiente|
|A4|Cobertura neta (04)|A3|pendiente|
|A5|Confirmación vigente (12–14)|A4|pendiente|

## Reglas de cada etapa

- [ ] Antes de empezar coordinar con Arturo y Horacio: `pos-page-content.tsx`, formulario, utilidades monetarias y bloque MP; reservar primero el contrato de operación para B y C. Seguir el [flujo de trabajo](../../standards/feature-pipeline.md). Reservar `reviews/plan-review-<n>.md` para revisiones reales.
- [ ] Extraer sólo lo que cambie: reglas puras en `utils/`, coordinación en `hooks/`, estado en contextos actuales, tipos y constantes en sus carpetas, operaciones en `services/`, acceso a datos en `data/`. Imports `@/`, kebab-case, Yup y `actionWrapper`. No nueva cola ni biblioteca de estado.
- [ ] Antes de UI consultar [refactor-log](../../refactor-log.md), reutilizar componentes globales y traducir juntos `messages/es.json` y `messages/en.json`. Consultar guías locales de Next antes de cambiar sus APIs. Revisar [impacto legal](../../legal/06-propuesta-de-cambios-en-la-app.md) al modificar pagos o almacenamiento y registrar sólo si corresponde en la implementación.
- [ ] Primero listar archivos coincidentes y revisar el filtro. Excluir `*.integration.test.*`; nunca ejecutar la suite sin filtro. Usar `bun run test <ruta-unitaria-revisada>` por archivo. `*.dbtest.*` sólo con `TEST_DATABASE_URL` desechable y `bun run test:db <filtro>`; sin base aislada, detener esa prueba. Por etapa: `bunx tsc --noEmit` y `bunx eslint <archivos>` sin errores nuevos. Las suites citadas están en `__tests__/features/`.
- [ ] Usar promesas controladas y almacenamiento en memoria para fallos y respuestas invertidas. Requerir cero pérdidas, duplicados, cruces y reemplazos de ediciones manuales. Si falla una garantía, frenar despliegue, preservar operaciones y pendientes y aplicar la reversión indicada. QA del usuario en entorno de prueba, nunca contra cobros reales.

## Etapa A1: QR recuperable (01, 05)

Estado: pendiente

Depende de: Sin etapa previa. Requisito R-A1. Archivos de partida: `features/marketplace/components/mp-dynamic-qr-block.tsx`, `features/sales/components/checkout-form/steps/checkout-single-step.tsx`, `features/sales/components/checkout-form/pos-checkout-form-content.tsx`, `features/sales/components/pos-page-content.tsx`.

- [ ] Reemplazar vaciado y proteger todos los caminos de abandono con la misma regla.
- [ ] Aceptación: Sólo la fila correspondiente recibe la referencia; no se pierde el detalle al salir.
- [ ] Pruebas: Ampliar `sales/checkout-single-step-mp-offline.test.tsx`: dos filas, cambio de importe y callback duplicado.
- [ ] QA manual del usuario: Con MP de prueba aprobado pulsar X, intentar cambiar de tienda y terminar; esperar un solo pago asociado.
- [ ] Verificar reversión: Suspender generación de nuevos QR, dejar terminar los ya cobrados.

## Etapa A2: Propuesta automática (02)

Estado: pendiente

Depende de: A1. Requisito R-A2. Archivos de partida: `features/sales/components/pos-page-content.tsx`, `features/sales/utils/calculate-deposit-prefill.ts`.

- [ ] Separar origen, revisión y conciliación de filas del JSX.
- [ ] Aceptación: Ni una propuesta vieja ni una respuesta de otra apertura pisan el reparto vigente.
- [ ] Pruebas: `sales/pos-screen-pricing.test.ts` más prueba de componente con respuesta diferida, seña y edición revertida.
- [ ] QA manual del usuario: Con actualización demorada dividir 60/40 y esperar: conservar ambos montos y mostrar sólo la diferencia.
- [ ] Verificar reversión: Desactivar reajuste automático; volver al ingreso manual.

## Etapa A3: Intento estable (03)

Estado: pendiente

Depende de: A2. Requisito R-A3. Archivos de partida: `features/sales/components/checkout-form/pos-checkout-provider.tsx`, `features/sales/components/checkout-form/pos-checkout-form-dialog.tsx`, `features/sales/services/create-pos-order.service.ts`, `features/sales/data/pending-orders-queue.data.ts`.

- [ ] Mover bloqueo y referencia fuera del diálogo; delimitar errores y limpieza por intento.
- [ ] Aceptación: Un resultado perdido se resuelve una vez y la siguiente venta usa otro ID.
- [ ] Pruebas: Agregar casos de promesa tardía al formulario y cola en memoria con aborto de escritura, doble envío y respuesta perdida tras alta.
- [ ] QA manual del usuario: Con una venta lista cortar al confirmar, volver y recuperar; esperar un pedido y ninguna limpieza de la venta siguiente.
- [ ] Verificar reversión: Frenar nuevas confirmaciones, resolver referencias en curso antes de retirar la nueva UI.

## Etapa A4: Cobertura neta (04)

Estado: pendiente

Depende de: A3. Requisito R-A4. Archivos de partida: `features/sales/utils/payment-surcharge.ts`, `features/sales/utils/validate-pos-payments.ts`, `features/sales/hooks/use-surcharged-payment-rows.ts`.

- [ ] Compartir cálculo sin alterar advertencias de sincronización.
- [ ] Aceptación: Pantalla y servidor coinciden en centavos, incluido vuelto y seña.
- [ ] Pruebas: `sales/payment-surcharge.test.ts` y `sales/pos-screen-pricing.test.ts`: porcentual, fijo, mixto, exceso, centavo y replay.
- [ ] QA manual del usuario: Con base 100 y tarjeta 10 % ingresar 100 y luego 110; esperar faltante 9,09 y luego cero.
- [ ] Verificar reversión: Mantener validador del servidor y bloquear combinaciones divergentes hasta corregir.

## Etapa A5: Confirmación vigente (12–14)

Estado: pendiente

Depende de: A4. Requisito R-A5. Archivos de partida: `features/sales/components/checkout-form/checkout-confirm-view.tsx`, `features/sales/components/checkout-form/pos-checkout-form-content.tsx`, `features/sales/components/checkout-form/steps/checkout-single-step.tsx`, `features/sales/utils/map-checkout-form-to-order-input.ts`.

- [ ] Aplicar evaluación antes y después de avisos, incluido teclado.
- [ ] Aceptación: El mismo motivo bloquea todos los accesos y pagar después no muestra cobro.
- [ ] Pruebas: `sales/checkout-confirm-blocked-reason.test.tsx`: cambiar mínimo o turno durante aviso y probar + sin múltiples.
- [ ] QA manual del usuario: Con pago diferido habilitado elegirlo y revisar saldo; cambiar turno antes de aceptar y esperar revisión nueva.
- [ ] Verificar reversión: Retirar atajos y exigir revisión explícita sin quitar validación común.
