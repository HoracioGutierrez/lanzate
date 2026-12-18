# `/new-sale` · Auditoría de mostrador y lectura local primero

Base `dev`, `31d6b44`. Necesita mejoras antes de cambiar la política del cobro. Objetivo: poder empezar a vender sin esperar a la red y que ningún refresco cambie la venta que se está confirmando.

Recorrido: `app/[locale]/(private)/new-sale` → `PrivateShell` → `pos-page.tsx:10-23` (tienda, sucursal, inicio, medios y formulario) → caja, carrito, cobro, servicios, cola y PWA. Revisión estática por flujo, no certificación de todos los archivos transitivos. Sin Bun ni node_modules: no se ejecutaron la suite, navegador, Supabase ni MP. Se ejercitaron funciones puras con Node 24. Las pruebas de cierre son propuestas, no resultados de QA. Sin cambios funcionales.

|Prioridad|IDs|Motivo|
|---|---|---|
|P0|01–04|Dinero recibido, importe o registro en riesgo|
|P1|05–17|Operación equivocada, datos cruzados o bloqueo|
|P2|18–26|Fricción, accesos y datos auxiliares|
|P3|27–28|Arquitectura y oportunidad de producto|

Referencias por archivo y línea. P = `features/sales/components/pos-page-content.tsx`; F = `checkout-form/pos-checkout-form-content.tsx`; Paso = `checkout-form/steps/checkout-single-step.tsx`; Inicio = `features/sales/context/pos-startup-context.tsx`. Carrera = depende del orden de eventos, falta reproducir en dispositivo. Prioridad por impacto, no frecuencia medida.

## P0 · Antes de ampliar el uso de la caché

### 01 · QR aprobado sin pedido finalizado
`mp-dynamic-qr-block.tsx:72-76,191-205` ofrece vaciar después de aprobar. `Paso:671,699` pasa el callback; `P:634` sólo hace `setCartItems([])`. La creación/cola está en otra vía (`F:305-350`). Puede existir pago externo y perderse el detalle de lo vendido.

**Cierre:** sustituir por «Pago recibido · terminar venta». Mantener referencia y líneas hasta tener pedido o pendiente durable. Probar aprobación → atrás/cierre/corte de red → reanudar: un pago, una venta, ningún segundo cobro.

### 02 · Una respuesta tardía pisa el pago editado (carrera)
`P:287-308` abre y al resolver `pricing.refresh()` recalcula con la fila original, no la actual. Puede reemplazar tarjeta, seña, división o referencia MP incluso con total idéntico. Contrastar `F:104-107,377-390`, que sí lee filas actuales ante rechazo.

**Cierre:** asociar propuesta a operación y apertura; sólo modificar una fila automática intacta. Demorar respuesta, dividir 60/40, editar y reabrir. Si varía la deuda, mostrar diferencia sin reemplazar pagos.

### 03 · Cierre durante el envío (carrera)
`F:96-98,333-431` crea ID y bloqueo dentro del componente que `pos-checkout-form-dialog.tsx:23-31,46-56` desmonta al cerrar. `checkout-confirm-view.tsx:158-163` bloquea confirmar, no volver; `F:479-490,588` deja volver y salir. Un éxito tardío limpia el carrito actual (`P:623-632`). `create-pos-order.service.ts:48-59` deduplica por tienda + referencia; una reapertura crea otra. No se comprobó duplicación real.

**Cierre:** fijar ID y contenido al primer envío, por encima del diálogo; bloquear salidas destructivas y limpiar sólo esa operación. Limitar el catch que encola a falta de respuesta, no a errores posteriores de UI. Probar doble Enter, cierre móvil y respuesta perdida tras confirmar en servidor. Reintento con mismo ID.

### 04 · Cobertura del bruto en vez del neto
`F:147-189,212-224` compara filas con total base. `use-surcharged-payment-rows.ts:38-53` calcula cobertura. Prueba aislada ejecutada con `allocatePaymentSurcharges` y `validatePosPayments` reales (`validate-pos-payments.ts:52-108`), PAID, base 100, tarjeta al 10 %:

|Ingresado|Neto|Falta|Online|Replay offline|
|---:|---:|---:|---|---|
|100,00|90,91|9,09|`paymentInsufficient`|`PAYMENT_SHORT` por 9,09|
|110,00|100,00|0|válido|sin advertencia|

El primero puede pasar el control de pantalla si el resto está completo. **Cierre:** compartir regla de cobertura en centavos; distinguir cambio en efectivo, exceso no efectivo, seña y sin pago. Mostrar faltante. Probar 100/110, centavo, recargo fijo, personalizado y mixto.

## P1 · Operación correcta y recuperable

### 05 · La aprobación MP no pertenece a una fila
`F:99-113,208-211,535-544` usa un booleano global y copia el mismo ID a todas las filas MP. `Paso:646-699` monta QR por fila. `verify-pos-mp-payments.service.ts:57-86` contrasta identificadores recibidos. Vincular operación, fila, preferencia e importe o limitar a un QR activo. Probar dos filas MP, edición, alias y reapertura sin reutilizar el pago previo.

### 06 · El borrador puede pasar al siguiente cliente
Cerrar sólo oculta (`create-multi-step-form-provider.tsx:144-145,171,183-188`). `P:266-271,293-298,698-709` vacía líneas o cambia tienda sin limpiar notas, cliente, fecha o dirección; `map-checkout-form-to-order-input.ts:45-52,71-88` aún los envía. Conservarlos al volver al mismo pedido, reiniciar al abandonarlo o quitar la última línea, respetando 01–03. Probar cliente A → volver → vaciar → B sin datos de A.

### 07 · Escáner y grilla aplican reglas distintas
`use-pos-barcode-handler.ts:103-136` incrementa sin límite y crea líneas sin `isDigital` ni inventario. `get-variant-by-barcode.action.ts:30-47` y `find-offline-variant-by-barcode.ts:35-40` sí entregan la marca digital, pero suman existencias de distintas sucursales. `use-pos-cart.ts:14-18,59-99` limita y conserva campos. `P:227-244` no repone `isDigital`; `F:123-132` decide si pedir email con esa marca. El servidor sí contrasta cantidad y email (`create-order-transaction.service.ts:315-328`). Unificar agregado por toque, Enter, cámara y pistola. Probar digital dos veces, última unidad, stock sólo en otra sucursal y copia local vieja.

### 08 · Códigos en vuelo cambian de venta (carrera)
`use-pos-barcode-handler.ts:48-60,82-115,145` encola cadenas; toma la tienda al procesar, no al capturar, y no contrasta la operación al volver del `await`. Desactivar el lector no cancela lo pendiente. `P:194-200,273-284` no espera esa cola. Capturar contexto por lectura. Probar ráfaga → cambiar tienda, abrir cobro o vaciar: no incorporar artículos a otra venta ni perder lecturas válidas sin aviso.

### 09 · Enter agrega el resultado anterior (carrera)
`use-pos-product-search.ts:34-58` espera 300 ms y conserva filas al cambiar texto o sucursal. El contador protege de respuestas tardías, no de filas ya publicadas. `P:331-370` y `use-keyboard-shortcuts.ts:176-182` permiten Enter si quedan filas, incluso durante carga. Asociar resultados a la clave exacta, seleccionar por ID y no por posición. Probar «pan» → «leche» → Enter antes de 300 ms, durante la espera y con reordenamiento remoto.

### 10 · Stock de una sucursal sobrescribe a otra (carrera)
`P:220-248` actualiza por variante sin comprobar sucursal al resolver. Pasar de 5 disponibles a 2 con 4 en el carrito no activa el aviso de cero. `use-pickup-branch-stock.ts:23-59` sí cancela y calcula faltantes para retiro alternativo, pero un fallo deja mapa vacío. Unificar lectura por clave y distinguir desconocido, insuficiente y vencido. Probar A→B→A en orden inverso, reserva y retiro en otra sucursal. Avisar sin recortar silenciosamente ni eliminar venta offline permitida.

### 11 · Cotización anterior aplicada al carrito nuevo (carrera)
`use-pos-cart-pricing.ts:46-106` incrementa secuencia al iniciar la siguiente solicitud, no al cambiar la clave. En ese intervalo puede aplicar precios viejos (`pos-cart-pricing.utils.ts:14-27`). El error y el último flete no están ligados a la clave. Un fallo anterior puede habilitar `isEstimated` para otro pedido; `F:203-218` lo trata distinto. Vincular resultado, flete y error a operación y clave completas. Probar cambio de modalidad, promoción, sucursal y vaciado con respuesta demorada. Desconocido no equivale a envío gratis.

### 12 · Confirmar no vuelve a validar la revisión visible (carrera)
`F:212-242,244-260,493-502` usa `canSubmit` al pasar al resumen; al enviar comprueba sólo parte de las condiciones. `checkout-confirm-view.tsx:40-44,158-163` admite botón o Enter salvo envío en curso. Si cambian mínimo, turno o medios, la decisión pudo caducar. Compartir validación al avanzar, confirmar y aceptar vencidos. Volver al resumen actualizado si cambia algo material. Probar cambios durante confirmación y Enter con Volver enfocado.

### 13 · Medios en carga y atajo de múltiples
`pos-payment-methods-context.tsx:21,49-59,232` distingue carga; `resolve-payment-methods.ts:20-28` ofrece lista general con `null`. `F:195-218` bloquea error y lista vacía, no carga sin datos. `Paso:124-145,773-786` oculta agregar si no se permite pago múltiple, pero `+` sólo mira si el modo lleva pago. El servidor sí valida (`create-order-transaction.service.ts:470-480`). Compartir disponibilidad entre atajo, botón y envío. Distinguir cargando, copia, vacío confirmado, rechazo y alternativa offline. Probar tienda sin múltiples y red lenta con sólo tarjeta.

### 14 · «Pagar después» muestra dinero que no se registra
`P:289-298` prepara una fila incluso sin cobro. `checkout-confirm-view.tsx:46-61,86-107` muestra método e importe; `map-checkout-form-to-order-input.ts:55-66` no envía pagos en UNPAID. Resumir «Sin cobro ahora», pendiente, o seña y saldo. Probar contado → pagar después → confirmar. Usar también modalidad efectiva para digital: `F:126` normaliza, el resumen lee el valor crudo (`checkout-confirm-view.tsx:52,117-118`).

### 15 · Error de inicio confundido con no tener tienda; sucursal sin salida
`Inicio:187-202,316-337` diferencia vacío y error. `P:476-486` sólo trata vacío. `pos-store-selector.tsx:67-76` ofrece `/stores/new` aun por error. No hay página estática de alta: coincide con `stores/[subdomain]/page.tsx`. El alta usa `CreateStoreButtonGate` (`first-store-cta.tsx:71`). `pos-branch-selector.tsx:74-87,120-150` puede quedar sin opciones ni reintento. `pos-checkout-footer.tsx:141-149` no exige sucursal pero `P:273-275` retorna sin explicar. Separar error, ausencia y sin copia; reintentar por sección. Al cambiar tienda invalidar la sucursal anterior (`use-pos-selection-sync.ts:52-60`). Probar alta y recuperación sin recargar.

### 16 · Reconexión conserva datos viejos de tienda
`Inicio:150-154,207-247` puede actualizar `storeData` pero conservar el objeto `selectedStore` del mismo ID. `P:137,168-172,289-291` y `F:204-211` consultan ese objeto. Si el servidor elige otra tienda, el cambio programático no pasa por el diálogo manual. `read-pos-snapshots.ts:75-90` permite otra tienda si falta la recordada. Derivar selección de ID + lista actualizada. Probar cambio de impuesto y tienda desaparecida: revisar diferencias, nunca trasladar el carrito automáticamente.

### 17 · Pendiente sin operador confirmado
`F:305-327` puede encolar como `unknown`; `select-sync-candidates.ts:28-40` trata ese valor como no asignado. `use-offline-order-sync.ts:61-65,285-300` aplica ese criterio a visibilidad y envío. En dispositivo compartido la atribución al cajero original queda incierta. Fijar operador al iniciar; si falta al guardar, conservar el trabajo y ofrecer recuperación explícita. Revisar históricos sin atribución sin borrarlos ni reasignarlos automáticamente. Probar relevo de cajero con pendientes.

## P2 · Mostrador y acciones auxiliares

|ID|Evidencia e impacto|Cambio y prueba de cierre|
|---|---|---|
|18|`pos-toolbar.tsx:10-30`: Cliente, Descuento y Pausar están desactivados, con texto fijo «Proximamente». Sólo vaciar tiene handler real.|Ocultar controles no disponibles; Cliente puede abrir la edición compartida con el cobro. Probar espacio útil en teléfono e idiomas ES/EN. No activar descuentos o pausa sin reglas de negocio.|
|19|`P:266-271,336` y `pos-toolbar.tsx:24`: X borra de inmediato y el botón se habilita incluso sin líneas. `pos-store-selector.tsx:116-121` permite pedir cambiar a la tienda ya elegida.|Desactivar si está vacío, ignorar la misma tienda y ofrecer deshacer para carritos sin pagos. Probar pulsación accidental con diez líneas y con QR aprobado.|
|20|`pos-checkout-footer.tsx:141-149` bloquea por mínimo, `use-keyboard-shortcuts.ts:103-107` y `P:273-284` permiten abrir con C. El formulario vuelve a bloquear; no es cobro confirmado por debajo del mínimo.|Una sola regla de apertura con explicación y faltante. Probar C/toque con mínimo, sucursal ausente y gate de caja.|
|21|`P:23,79,88-95,473,488`: últimas ventas dependen de `shadcn/hooks/use-mobile.ts:3` (768) y columna `lg` (1024). Entre ambos no aparece el acceso táctil de esos dos lugares.|Mostrar acceso cuando se oculte la columna. Verificar 767, 768, 900 y 1024 px, horizontal y pantalla completa.|
|22|`P:490-500,529-539` monta dos búsquedas ocultando una por CSS. `pos-search-bar.tsx:16-26` registra `/` dos veces; `P:337-400` usa el primer nodo, que puede estar oculto.|Un buscador activo o referencia visible; probar foco, flechas y Escape en tableta con teclado. Aislar atajos durante cámara, confirmación de tienda, cola, historial y éxito, ausentes del predicado `P:324-330`.|
|23|`pos-search-results.tsx:215-218` agrega por toque sin limpiar; Enter sí limpia (`P:368-370`). En móvil el overlay de `P:521-540` puede seguir tapando carrito y cobro.|Propuesta: botón «Ver carrito (n)» o cerrar al agregar, preservando búsqueda múltiple intencional. Probar dos artículos y cobro con una mano.|
|24|`P:165-174` inicializa PICKUP. `resolve-branch-fulfillment-options.ts:17-35` prioriza elección válida sobre el valor de tienda. Node confirmó que con DELIVERY predeterminado y ambos permitidos resulta PICKUP.|Distinguir sin elección de elección explícita. Aplicar predeterminado una vez por venta y respetar cambios manuales al refrescar.|
|25|`use-pos-last-orders.ts:23-39`, `use-pos-last-orders-drawer.ts:22-41` conservan listas en error incluso tras cambiar tienda; `use-pos-top-products.ts:50-64` puede mantener las anteriores si no hay copia. `pos-last-orders.tsx:82` construye enlaces con subdominio actual.|Conservar sólo para la misma clave; etiquetar fecha. A → B con fallo: nunca filas A enlazadas a B. Probar también cambio de turno.|
|26|`pos-last-orders-drawer.tsx:37-56` marca no conectado ante cualquier error de MP, oculta la sección y no restablece ese indicador al recibir pagos en el mismo montaje.|Distinguir fallo temporal, ausencia de conexión MP y lista vacía. Capturar fallo de red y ofrecer reintento. Probar error → éxito sin remontar.|

## P3 · Arquitectura y producto

**27 · Responsabilidades duplicadas.** `P:220-432` mezcla consulta, actualización de stock, preparación de pago y teclado. `F:244-433` arma datos, escribe, encola y recupera. Los ítems 02, 07 y 20 demuestran divergencias. Extraer comandos de carrito y confirmación en `features/sales/hooks` y decisiones puras en `utils`, contratos en `types`; mantener almacenamiento en `features/offline` y caja en `cash-registers`. No reemplazar providers ni agregar otro store global. Aceptación: todas las entradas usan las mismas reglas. Usar componentes globales y traducciones del proyecto.

**28 · Comprobante al terminar.** `checkout-success-overlay.tsx:24-49` tiene autocierre y salida; no ofrece acceso directo al comprobante. Evaluar botón secundario «Ver/Imprimir» con ID real y ruta existente `stores/[subdomain]/orders/[orderId]/print`, sin quitar Enter para la siguiente venta. Un pendiente debe decir «Guardada en este dispositivo», no ofrecer comprobante definitivo. Validar con cajeros si evita abrir historial.

## Lectura local primero: viable por recurso, no por inversión global

Hoy `Inicio:120-196,293-337,415-467` espera acciones antes de leer snapshots. `decide-pos-data-source.ts:29-44` decide **después** de una respuesta. Cambiar sólo esa función no adelanta nada y puede ocultar un rechazo. Separar dos decisiones: qué se puede mostrar mientras se espera y qué sigue siendo válido cuando responde el servidor. Mantener acciones Next → servicios → Prisma/Supabase. No conectar la vista directamente a la base.

|Superficie|Primer resultado propuesto|Revalidación y límite|
|---|---|---|
|Documento y shell|Mantener estrategia actual inicialmente. `private-shell.tsx:68-140` espera datos de servidor antes de hidratar.|El SW trata `/new-sale` como documento permitido (`offline.constants.ts:34,77`; `sw-handlers.ts:355-364`, umbral 6 s). Cambiar hooks no elimina esa espera en recarga directa. Medirla aparte; no servir indiscriminadamente HTML privado viejo.|
|Identidad y selección|Resolver operador una vez para trabajo local vigente; respetar memoria de tienda y sucursal. `resolve-local-owner-id.ts:70-111` puede esperar; no repetir por tecla.|Sin identidad fiable, no mostrar copia ni paralizar camino remoto. Revalidar lista y tienda; al elegir otra invalidar contexto de forma sincrónica. Sucursal del turno prevalece, luego selección válida, recordada y principal.|
|Tiendas, sucursales y ajustes|`read-pos-snapshots.ts:16-94` reconstruye tiendas + sucursales + ajustes y número opcional. Priorizar tienda solicitada; no presentar otra como equivalente.|Reusar `getPosStartupAction` y `getPosStoreDataAction`. `get-pos-store-data.service.ts:53-111` devuelve resultados por sección. No reemplazar una sección buena por null ante fallo parcial ni marcar todo fresco.|
|Turno y caja|El snapshot anterior **no contiene turno**. Usar registro de dispositivo y operaciones pendientes, no inferir «sin caja».|`use-my-cash-shift.ts:46-59,120-148,194-215` aplica semilla una vez por tienda. Una semilla local vacía puede consumir la remota. Integrar revisión explícita una sola vez, preservar apertura local, cierre pendiente y conflicto. No depender de que desaparezca todo `savedAt` (`P:146-154`). Probar obligatoria, opcional y desactivada; movimientos, proveedores, arqueo, retiro y cierre conservan sus acciones.|
|Catálogo y búsqueda|`getOfflineCatalog` y `searchOfflineCatalog` inmediatos con clave operador/tienda/sucursal/consulta normalizada. Aplicar demora sólo a red. No ocultar filas válidas con skeleton al revalidar.|`search-offline-catalog.ts:30-41,60-80` tiene precio de lista, stock bruto y prioriza código exacto; `search-pos-products.service.ts:69-84` incorpora promociones y disponibilidad. Misma variante seleccionada aunque se reordene; no presentar ausencia local como definitiva.|
|Código de barras|Resolver coincidencia inequívoca local, una intención por lectura.|Confirmar identidad y stock de sucursal en segundo plano. No agregar dos veces al volver la red; si cambia la correspondencia, pedir revisión. Sin coincidencia probar acción antes de «no encontrado».|
|Carrito, retiro, impuestos, flete, promociones y mínimo|`pos-cart-pricing.utils.ts:38-61` estima con datos del carrito. Indicar «Estimado» desde el primer cálculo local.|`previewPosCartAction` y stock del destino real. Con conexión, validar importe de la revisión vigente antes de cobrar; resaltar cambios y pedir aceptación. Sin red conservar reglas y advertencias offline. No confundir error de negocio con falta de respuesta.|
|Medios y condiciones de cobro|Leer `readPosMethodsSnapshot` por tienda y sucursal válidas. Conservar claves de medios personalizados. Publicar origen y fecha antes del pedido silencioso.|Mantener deduplicación y `ensureFresh` de `pos-payment-methods-context.tsx:98-140,179-233`. Revalidar con intención, apertura si obsoleto y reconexión. Reconciliar mínimo, seña, fiado, múltiples, notas, cliente y recargos sin reemplazar edición. QR, transferencias recientes y aprobación MP no salen de caché.|
|Número y recibo|Número local sólo orientativo, ocultarlo o marcarlo provisional durante desconexión.|Tras venta o sincronización refrescar número, stock afectado e historial. Único número definitivo: respuesta de venta. No incrementar el guardado como reserva.|
|Top, últimas ventas y panel|Top ya tiene snapshot (`use-pos-top-products.ts:50-64`). Mostrarlo diferido. Historial remoto: conservar en memoria sólo misma clave.|No confundir `recentSynced` con historial completo. No agregar persistencia de compradores para optimizar widgets. Actualizar al abrir, manualmente y ante `POS_SALE_COMPLETED_EVENT`; no bloquear venta.|
|Escrituras y pendientes|`lanzate_pos` es cola durable, separada de `lanzate_offline` (copias). Banner, revisión, reintento y descarte continúan consultando cola.|No revalidar mutaciones como lecturas. Preservar `clientReferenceId`, importe esperado, campañas, recargo y turno. Reusar orden de sincronización, bloqueo entre pestañas, backoff y revisión (`use-offline-order-sync.ts:285-376`). Fallo al guardar: no vaciar. Rechazo explícito: corregir, no encolar como falta de red.|

### Contrato de actualización y condiciones ocultas

1. **Contexto y carrera.** Capturar generación de sesión, operador, tienda, sucursal y clave de recurso; añadir versión de carrito o consulta donde corresponda. Iniciar lectura local y revalidación sin poner una detrás de otra. Publicar local si es válida y la red no se adelantó. Si la red gana, ninguna lectura tardía la reemplaza. Una petición en vuelo por clave. Una revisión antigua no puede modificar ni UI ni almacenamiento. Respetar `requestRef`, `sectionSeqRef`, esquema y epoch también después de cada espera.
2. **Estados separados.** Sin datos + pendiente: skeleton. Copia: visible con fecha, actualizando sin bloquear búsqueda. Éxito, incluso lista vacía: sustituir sólo esa sección y persistir. Sin respuesta: mantener copia marcada; sin copia, ofrecer reintentar. Denegación explícita: retirar datos afectados, detener cobro, activar revalidación de acceso; no borrar pendientes. Error no tipado: no inventar autorización ni éxito. No hacer depender conexión o turno de un único banner; añadir origen de catálogo y precios, hoy ausentes de `Inicio:473-480`.
3. **No hay garantía de copia.** `offline.constants.ts:55,101-110` limita precarga a 5 tiendas, 10 sucursales por tienda, páginas de 300, intervalo mínimo habitual de 6 h y memoria de catálogo de 10 min. No son plazos de validez comercial. La precarga puede omitir catálogo. Tratar caché ausente, parcial, bloqueada, incompatible o sin cuota como casos normales. Si IndexedDB tarda, la red debe poder ganar.
4. **Dos escritores.** `write-pos-snapshots.ts:37-66` exige sucursales y ajustes; `run-offline-preload.ts:160-165,499-525` puede guardar secciones nulas y desplazar una copia usable. `Inicio:392-467` actualiza secciones en memoria sin persistir siempre el agregado. Compartir una política de escritura versionada con precarga, sin rejuvenecer secciones no consultadas. Comparar revisiones de origen, no sólo hora de llegada.
5. **Catálogo parcial.** `run-offline-preload.ts:545-593` guarda páginas antes de limpiar sobrantes y marcar completo; `offline-snapshots.data.ts:85-96` lee por tienda y operador. Una recarga interrumpida puede mezclar generaciones. Para resultados provisionales señalar cobertura parcial; para publicar una copia completa usar generación activa y promoverla sólo al terminar, conservando la anterior hasta entonces. Invalidar memoria en otras pestañas. Medir consumo antes de duplicar catálogo.
6. **Reintentos sin tormenta.** `offline-bootstrap.tsx:182-217,264-326` ya coordina precarga, visibilidad y reconexión. Priorizar interacción sobre precarga, agrupar invalidaciones, evitar pedir dos veces al abrir cobro y no confundir un navegador online con servidor disponible. No generar una nueva venta por reconexión. Si cambian los datos persistidos o sus plazos, registrar la decisión en el proceso legal del proyecto antes de desplegar.

### Secuencia reversible y criterios de salida

1. **Línea base y correcciones.** Reproducir 01–04 y cubrir identidad, selección y edición de 05–17 antes de permitir que un refresco modifique cobro. Medir entrada directa y navegación interna por separado. Registrar p50/p95 hasta buscador utilizable, primer resultado, primer agregado, cobro habilitado y confirmación; contar peticiones, aciertos locales, conflictos y pendientes. Sin datos de clientes. No se ofrecen tiempos inventados.
2. **Piloto sólo lectura.** Activación independiente por superficie/tienda. Primero Top, búsqueda y escáner; luego inicio y cambio de contexto con caja reconciliada; finalmente medios y precios. Mantener acciones y formatos antiguos donde sea posible. Una regresión desactiva esa superficie y vuelve a red primero sin borrar ninguna cola. No cambiar el SW junto con el primer piloto.
3. **Pruebas existentes a ampliar.** `__tests__/features/offline/{decide-pos-data-source,pos-snapshots,run-offline-preload}.test.ts` y `__tests__/features/sales/{pos-startup-context.offline,use-pos-product-search.offline,use-pos-barcode-handler.offline,pos-page-content-store-change,pos-page-content-shortcuts}.test.tsx`. Comprobar el estado **antes** de que responda red y el posterior. Mantener pruebas de rechazo y de operador distinto. Ejecutar `bun run test`, lint y tipos disponibles; pruebas DB sólo en base desechable mediante `bun run test:db`.
4. **Aceptación manual.** Dueño y empleado, dos tiendas, tres modos de caja, dos pestañas, teléfono/tableta/escritorio y lector. Caché fría, caliente, antigua y parcial; red rápida, lenta, sin conexión, reconexión durante edición y pérdida de respuesta tras commit. Probar contado, mixto, seña, pagar después, retiro alternativo, envío, vencidos, digital y MP en entorno de prueba. Cortar internet entre apertura → venta → movimiento → cierre; comprobar orden y una sola contabilización tras volver. Verificar revisión y descarte explícito.
5. **Habilitar sólo si** una copia útil permite buscar antes de la respuesta remota, la carga fría no se serializa detrás de IndexedDB, mejora el p95 de uso en caliente y no hay cruces de contexto, pagos pisados, líneas duplicadas ni pérdida de pendientes en la matriz. Si falla una condición de integridad, detener el despliegue aunque baje la latencia.

## [RISK ASSESSMENT]

**Alto para un cambio global.** Revisión humana de caja, pagos y sincronización antes del piloto transaccional. La oportunidad inmediata es acelerar la lectura, no relajar la confirmación de dinero. La caché describe lo último conocido; el borrador es lo que eligió el cajero; la cola representa trabajo durable pendiente; la orden confirmada es el registro definitivo. Ninguno debe reemplazar automáticamente al otro.
