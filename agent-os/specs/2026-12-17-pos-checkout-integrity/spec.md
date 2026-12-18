# Spec: A · Integridad del cobro y registro único

17/12/2026 · Diseño para revisar. [Requisitos](planning/requirements.md) · [Tareas](tasks.md)

[A · pos-checkout-integrity](../2026-12-17-pos-checkout-integrity/spec.md) · [B · pos-cart-consistency](../2026-12-17-pos-cart-consistency/spec.md) · [C · pos-operation-context](../2026-12-17-pos-operation-context/spec.md) · [D · pos-counter-ux](../2026-12-17-pos-counter-ux/spec.md) · [E · offline-cache-first](../2026-12-17-offline-cache-first/spec.md)

## 1. Resumen y alcance

Conservar el cobro, las elecciones y la identidad de cada intento hasta resolverlo. Primero P0 01–04, con 05 junto a 01; después 12–14.

**Fuera de alcance:** Cambiar proveedor MP, devolver dinero automáticamente, crear cola paralela, modificar el historial o invertir lecturas. No prometer recuperación tras borrar almacenamiento.

## 2. Estado del código de partida

`MpDynamicQrBlock` informa aprobación y llama `onClearCart`; `CheckoutSingleStep` la pasa hasta `PosPageContentInner`, donde sólo vacía líneas. En `PosCheckoutFormContent` se propaga el pago a todas las filas MP, se crea `clientReferenceId` al montar y se espera `enqueuePendingOrder` antes de limpiar. `createPosOrderService` ya busca por tienda y referencia. No hay duplicación demostrada. Lectura estática sobre `31d6b44`; los recorridos con latencia son hipótesis verificables, no resultados de navegador. Las rutas abreviadas se resuelven en el inventario por etapa de [tareas](tasks.md).

`mp-dynamic-qr-block.tsx:72–76,202` → `checkout-single-step.tsx:671,699` → `pos-page-content.tsx:634` es el camino de vaciado. El reajuste usa la propuesta original en `pos-page-content.tsx:287–308`; la referencia nace en `pos-checkout-form-content.tsx:96`. `pending-orders-queue.data.ts:51–74` ya espera `tx.oncomplete`: preservar y probar esa garantía, no reconstruirla.

## 3. Diseño, decisiones y alternativas

### A1 · Recibir no es registrar

Antes de generar QR, identificar la operación y fila estable, importe en centavos y preferencia. Asociar la respuesta externa al pago y su referencia una sola vez. Un callback repetido no agrega cobros. Si llega tarde o el monto ya cambió, mostrar conciliación pendiente del original, nunca acreditar la fila actual. No tomar un indicador global ni una copia local por aprobación. Tras aprobación, inmovilizar lo recibido: «Pago recibido · Terminar venta» conduce a completar datos faltantes y confirmar el pedido, no dispara un segundo pago. Interceptar X, última línea, vaciar, abandono, atrás y cambio de contexto por la misma guarda. Si falta red o falla la persistencia, mantener detalle y ofrecer continuar sin volver a generar QR. No descartar una operación ante cambio de sesión; interrumpir su visualización a otro operador.

### A2 · Editar mientras llega la cotización

Capturar operación, apertura, revisión del carrito, ID, origen y revisión de fila propuesta. Al terminar `pricing.refresh()` leer filas actuales; sólo reajustar si sigue una única propuesta intacta de la misma apertura, con método y monto originales y sin cobro. Recalcular recargo o seña automática según corresponda. Una edición aunque vuelva al valor anterior sigue siendo manual. No reescribir división, clave personalizada, seña manual ni referencias. Si varió la deuda, informar diferencia y renovar consentimiento. No resucitar filas eliminadas. B3 aportará la vigencia del cálculo, sin cambiar este contrato.

### A3 · Máquina del intento

La operación vive en el proveedor existente por encima del diálogo; su ID local no es el número de orden ni la referencia de cobro MP. El envío pertenece al intento, no al montaje. Separar preparación y errores de red del renderizado y de los efectos posteriores al éxito.

|Estado y evento|Transición, identidad y efectos|
|---|---|
|Borrador → revisar|Sin intento enviado. Cerrar y volver conserva la operación. Una edición exige revisar otra vez.|
|Confirmar válido|Bloqueo sincrónico antes del primer await. Crear una vez `clientReferenceId`, congelar contenido, operador, tienda y revisión. Enter repetido no envía.|
|Enviando → volver|No habilitar otro envío ni abandonar. Reabrir muestra el mismo progreso. No convertir un fallo de UI tras éxito en error de transporte.|
|Sin respuesta o desconexión permitida|Resultado incierto: mismo ID y contenido. Si el flujo permite cola, guardar bajo esa clave; de lo contrario conservar y reconciliar con el mismo intento. Nunca repetir cargo MP.|
|Escritura abortada|Sin mensaje de éxito ni limpieza; conservar bloqueo contra otro intento y permitir reintentar guardado. Comprobar fin de transacción IndexedDB, no sólo inicio del pedido.|
|Escritura durable|Mostrar pendiente local; el sincronizador existente es el único que reenvía esa referencia. No duplicar si llega éxito tardío.|
|Rechazo explícito|No encolar como caída. Mostrar corrección; sólo después de rechazo definitivo sin alta puede una revisión distinta iniciar otro intento. Con pago externo, conservar vínculo y exigir conciliación.|
|Servidor confirma|Resolver una vez por referencia. Limpiar sólo si es la operación correspondiente; nunca un carrito más reciente. Una nueva venta genuina obtiene otra identidad aunque repita artículos.|

### A4 · Una regla económica

Extraer resultado puro compartido con `validatePosPayments`, sin importar servicios de servidor en cliente. Usar `paymentMethodKey`, `netCents` y `surchargeCents` de las utilidades actuales con sus redondeos. Primero neto no efectivo: el exceso no da vuelto. Luego efectivo en orden, imputar sólo saldo cubierto más su recargo, separar entregado y vuelto. Aplicar fijo una vez por fila con base positiva, porcentaje sobre lo cubierto. Ejemplo mixto: tarjeta 55 al 10 % cubre 50; efectivo 60 sin recargo completa 100 y devuelve 10. Base $100, tarjeta al 10 %: $100 cubren $90,91, faltan $9,09; $110 cubren $100. Probar centavo en ambos lados. PAID requiere saldo cero; reserva admite parcial según mínimo de seña vigente; sin pago no hay importe recibido. Mantener advertencias del replay (`PAYMENT_SHORT`, `PAYMENT_OVER_NON_CASH`), no usarlas para relajar confirmación online.

### A5 · Confirmación vigente

Una evaluación pura devuelve permitido, motivo y revisión. Consumir al avanzar, al enviar por clic o Enter y después de confirmar vencidos. Contrastar operación, turno y sucursal, modalidad real, dirección o retiro, cliente, notas, email digital, precio vigente o excepción offline expresa, mínimo, cantidades, vencimientos, modo habilitado, medios vigentes, aprobación y cobertura. Carga sin datos no equivale a lista habilitada; error no habilita medios. Si cambia una condición, volver a mostrar resumen con diferencia antes del envío. Botón y `+` comparten permiso de múltiples y foco; Enter sobre Volver no confirma. UNPAID muestra «Sin cobro ahora» y saldo, sin filas enviadas. El servidor conserva la decisión final.

## 4. Datos, permisos e interfaz

Mantener contrato de `createPosOrderAction`, comprobación externa en `verifyPosMpPaymentsService`, transacción y cola actual. Mostrar faltante, vuelto, pendiente o referencia confirmada; no registrar datos bancarios nuevos. Mantener el alcance de `can_create_orders` y las validaciones de tienda en las acciones. No ampliar permisos ni proponer migración del servidor. Si falta una confirmación, mostrar el estado real en vez de anticipar éxito.

## 5. Riesgos y coordinación

¿Debe admitirse más de un QR simultáneo por venta? No activar esa posibilidad sin conciliación individual. Si no se puede distinguir qué fila recibió un QR, permitir sólo un QR en curso hasta resolverlo.

Antes de implementar, acordar entre Arturo y Horacio el orden de edición de `pos-page-content.tsx`, formulario, utilidades monetarias y bloque MP; reservar primero el contrato de operación para B y C. Comparar [hoja de ruta](../../branch-plan.md) y cambios concurrentes antes de cada etapa. No reabrir el [arranque agrupado](../2026-12-01-pos-new-sale-fast-load/spec.md), la [PWA](../2026-12-05-offline-pwa-compliance/spec.md) ni [cajas](../2026-11-10-cajas/spec.md): se conservan las acciones por sección, el soporte sin red y los tres modos de turno. La [auditoría offline](../../audits/offline-pwa.md) es antecedente, no evidencia de QA de estas etapas.

## 6. Estimación y verificación

Estimación orientativa de desarrollo y pruebas por entrega, sin tiempo de decisiones, revisión externa ni QA del usuario:

|Etapa|Esfuerzo y motivo|
|---|---|
|A1|2–3 días por callbacks y salidas|
|A2|1 día por control de ediciones|
|A3|2–3 días por coordinación de servidor y cola|
|A4|1–2 días por combinaciones monetarias|
|A5|1–2 días por modos y atajos|

## Trazabilidad

Fuente: informe de la conversación, no la numeración histórica de cajas o PWA. §1 declara 28 puntos (4 P0, 13 P1, 9 P2, 2 P3). Se conservan sólo los identificadores explícitos 01–17. Las etiquetas locales de §4–5 no son IDs ni prioridades originales. «Código» indica lectura; «carrera» exige reproducción; «propuesta» no equivale a aprobación. P = `pos-page-content.tsx`; F = `pos-checkout-form-content.tsx`; Paso = `checkout-single-step.tsx`. Cada etapa remite a su requisito R y a la prueba del mismo nombre en tareas.

|Fuente|Hallazgo o propuesta|Evidencia / estado|Responsable único|Criterio y prueba|
|---|---|---|---|---|
|§2 P0 01 y §4 Terminar venta|Vaciar tras QR|Código: `mp-dynamic-qr-block.tsx:202` → P:634|A1|Aprobación → X → terminar: una venta, sin perder líneas|
|§2 P0 02|Propuesta pisa pago|Carrera P:287–308|A2|Demorar actualización y conservar 60/40|
|§2 P0 03|Reapertura con otro ID|Riesgo F:96 y diálogo:47; no duplicación reproducida|A3|Perder respuesta y repetir con igual referencia|
|§2 P0 04|Cobertura bruta|Cálculo del informe y F:182–189|A4|Tarjeta 100/110, faltante 9,09/0|
|§3 P1 05|MP global|Código F:535–544|A1|Dos filas, sólo la correcta queda vinculada|
|§3 P1 06|Cliente heredado|Código P:266–271 y reapertura|C1|Volver conserva; terminar limpia|
|§3 P1 07|Escáner difiere de grilla|Código `use-pos-barcode-handler.ts:115`|B1|Mismo digital por ambos caminos|
|§3 P1 08|Códigos pendientes|Carrera del lector:48–119|B2|Respuesta tras vaciar no agrega|
|§3 P1 09|Enter anterior|Carrera `use-pos-product-search.ts:34`|B2|Cambio antes de 300 ms sin alta vieja|
|§3 P1 10|Stock cruzado|Carrera P:220–248|B3|A→B→A invertido, gana último A|
|§3 P1 11|Cotización vieja|Carrera `use-pos-cart-pricing.ts:59`|B3|Cambiar entrega, descartar flete y error viejos|
|§3 P1 12|Resumen vencido|Código F:244–260|A5|Cambiar mínimo durante aviso; volver a revisar|
|§3 P1 13|Múltiples por teclado|Código Paso:141–145|A5|Botón y + bloqueados juntos|
|§3 P1 14|Pagar después|Código `checkout-confirm-view.tsx:105`|A5|Sin efectivo en resumen ni envío|
|§3 P1 15 y §4 Reintentar|Falta tienda vs error|Código `pos-store-selector.tsx:69`|C2|Error de sucursal → reintento sin alta falsa|
|§3 P1 16|Tienda obsoleta|Código `pos-startup-context.tsx:229`|C2|Reconectar mismo ID y ver ajuste vigente|
|§3 P1 17|Operador desconocido|Código F:310|C3|Relevo sin reasignación|
|§4 Herramientas|Cliente, Descuento, Pausar|Propuesta ante `pos-toolbar.tsx:24`|D1|Editar cliente compartido; ocultar inactivos|
|§4 Vaciar|Borrado inmediato y sin líneas|Código P:266; deshacer propuesto|D1|Vacío inactivo; restaurar sólo en contexto válido|
|§4 Selección|Misma tienda|Código P:204|D1|Reelegir no pide borrar|
|§4 Cobrar|Atajo vs botón|Código P:273 y pie:144|D1|Con mínimo incumplido no abre por C|
|§4 Entrega|Predeterminado ignorado|Código P:165|D1|Envío válido inicial y elección manual estable|
|§4 Foco|Dos buscadores|Código P:490,529|D2|Una entrada activa y foco visible|
|§4 Móvil|Overlay; Ver carrito propuesto|Código P:521–540|D2|Agregar deja carrito accesible|
|§4 Tableta|Últimas ventas táctil|Umbrales P:88–95; validar dispositivo|D2|Abrir a 900 px sin teclado|
|§4 Historial|Filas de otra tienda|Carrera `use-pos-last-orders.ts:31`|D3|Fallo en B no muestra A|
|§4 Actividad MP|Error oculta panel|Código `pos-last-orders-drawer.tsx:42`|D3|Fallar y recuperar sin desmontar|
|§4 Comprobante|Ver/imprimir|Propuesta ante `checkout-success-overlay.tsx:49`|D3|Sólo ID confirmado; Enter sigue disponible|
|§5 Preparar y confirmar|Separar formulario, Paso y errores|F:244–431, Paso:124|A3|Una operación y envío compartido; A5 consume|
|§5 Carrito|Extraer comandos de la página|P:359–371|B1|Una regla y pruebas de paridad|
|§5 Contexto|Separar selección de UI|Inicio y P:123|C2|Reintento sin cambiar borrador|
|§5 Presentación|Teclado y vista sin reglas duplicadas|P:321–432|D2|Sólo manda comandos habilitados|
|§6–8 Datos|Lecturas locales, riesgos A–D|Red primero; dos escritores|E0|Red y precarga en orden inverso; E1, E2 y E4 consumen el contrato|
|§8 E Navegación|HTML y espera antes de hidratar|sw-handlers.ts:355 y PrivateShell|E3|Medir recarga con y sin control|
|§9–10 Validación|Secuencia y 19 escenarios|QA pendiente|E5|Comparar línea base y revertir con pendientes|

Orden de §9: críticos A1–A4 → reglas comunes A5/B1 → carreras B2–B3/C → mostrador D → catálogo E1 → arranque E2 y documento E3 → lecturas comerciales E4 → QA E5. E0 prepara mediciones. D es anterior por conveniencia, no requisito para E. La opción C del pedido nombra las dos capas, no el paquete C de contexto.
