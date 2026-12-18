# Spec: E · Offline Cache First, opción C

17/12/2026 · Diseño para revisar. [Requisitos](planning/requirements.md) · [Tareas](tasks.md)

[A · pos-checkout-integrity](../2026-12-17-pos-checkout-integrity/spec.md) · [B · pos-cart-consistency](../2026-12-17-pos-cart-consistency/spec.md) · [C · pos-operation-context](../2026-12-17-pos-operation-context/spec.md) · [D · pos-counter-ux](../2026-12-17-pos-counter-ux/spec.md) · [E · offline-cache-first](../2026-12-17-offline-cache-first/spec.md)

## 1. Resumen y alcance

Lectura local primero en dos capas: navegación controlada por Service Worker y datos POS de IndexedDB. Mostrar lo elegible antes de la red, refrescar sin cambiar la venta. Activar después de validar A–C; D es el orden sugerido, no una dependencia.

**Fuera de alcance:** Reescribir pagos, carrito, turno o cola; cachear mutaciones, confirmaciones externas, API, RSC o tienda pública; editar el worker generado. E prueba contratos de A–C pero no los implementa.

## 2. Estado del código de partida

`PosStartupProvider` espera `getPosStartupAction` antes de `readPosStartupSnapshot`; `usePosProductSearch` demora 300 ms y usa catálogo ante excepción. `handleAllowedDocument` prioriza red con umbral de 6 s; `handleImage` ya revalida en segundo plano. `saveSnapshot` fecha la escritura, no el inicio de la solicitud. Son mecanismos distintos. Lectura estática sobre `31d6b44`; los recorridos con latencia son hipótesis verificables, no resultados de navegador. Las rutas abreviadas se resuelven en el inventario por etapa de [tareas](tasks.md).

Contrastar `pos-startup-context.tsx:120–165,293–337`, `use-pos-product-search.ts:43–56`, `offline-snapshots.data.ts:24–50`, `sw-handlers.ts:355–429,524–558` y `private-shell.tsx:68–140`. Los riesgos de §8 del informe se verifican por separado: A (decisión tardía) en E0, B (copia ausente) en E1/E2, C (escritores) en E0, D (ediciones) en E4 y E (espera del documento) en E3.

## 3. Diseño, decisiones y alternativas

### E0 · Línea base y coordinación de lectores y escritores

**Cache-first estricto** devuelve copia elegible y sólo consulta red al faltar, apropiado para un recurso inmutable versionado. **Mostrar y revalidar (SWR)** inicia las dos vías sin dependencia serial, muestra una copia útil y contrasta el dato con la red. La opción C usa principalmente lo segundo. No cambiar sólo `decidePosDataSource`, que decide tras la respuesta, ni descargar todas las tiendas antes de presentar la POS.

**Antigüedad no equivale a cobertura.** `features/offline/constants/offline.constants.ts:55,101–110` y `run-offline-preload.ts:392–399,514–560` limitan la precarga a 5 tiendas y 10 sucursales por tienda, con páginas de 300 productos. La precarga normal tiene intervalo mínimo de 6 h y la memoria de catálogo dura 10 min. Puede omitirse el catálogo. Ninguno de esos números es el plazo de validez de un precio, permiso o documento privado.

#### Protocolo para cada sección

1. Capturar generación de sesión, identidad disponible, clave de recurso, esquema y revisión de contexto B/C. Sin identidad fiable no publicar copias privadas; dejar avanzar la acción remota autenticada sin esperar a IndexedDB. No persistir si no puede vincularse la respuesta a su propietario. Inicio y cambio de ámbito invalidan las solicitudes anteriores antes del debounce. Compartir una petición por clave en curso; no repetir por foco, apertura y reconexión simultáneos. Prioridad al mostrador sobre precarga.
2. Iniciar lectura de memoria/IndexedDB y acción remota en paralelo cuando corresponda. Copia válida primero: mostrar con origen y fecha, sin borrar la vista mientras se actualiza. Red válida primero: cerrar esa revisión a cualquier lectura local tardía, aunque la escritura falle. No inferir falta de red por lentitud. Sin copia, mostrar carga de la sección; si el almacenamiento falla o está bloqueado, continuar por red sin esperarlo.
3. Lista vacía completa del servidor sustituye filas anteriores; ausencia, registro incompatible, operador distinto o sección incompleta no son una lista vacía. Sólo mostrar partes válidas. Copia antigua admisible: orientativa y fechada, actualizar inmediatamente; no usarla para certificar reglas comerciales. Si fallan red y copia, recuperación C2. Ante rechazo explícito retirar el recurso, cerrar su generación, impedir reaparición por otra pestaña o respuesta tardía y revalidar acceso. No tratar rechazo como desconexión. Error técnico sin semántica clara: indicar fallo, no autorizar ni inventar éxito. Revalidar al volver la red, recuperar visibilidad o pedir actualización, agrupando con `offline-bootstrap.tsx`.
4. **Dos escritores.** Precarga y POS deben pasar por el mismo adaptador de escritura condicional por propietario, sección y clave. Preferir versión comparable del origen cuando exista. Sin ella, proponer contador monotónico compartido asignado al iniciar por recurso, no al recibir, reservado en transacción corta de metadatos. No demorar la UI por esa reserva: si no se consigue oportunamente, continuar lectura remota sin publicar en almacenamiento compartido. Comparar en una sola transacción de lectura y escritura generación vigente, versión ya publicada y época de sesión antes de guardar. No sostener transacciones durante la red. Una actualización parcial no rejuvenece secciones que no consultó. Una denegación deja barrera contra respuestas antiguas incluso tras quitar el dato. `savedAt` sirve para mostrar antigüedad, no para ordenar solicitudes. Ejemplo: precarga 7, POS 8, llega 8 y luego 7: memoria y disco siguen en 8. Probar el mismo caso con dos pestañas, cierre de sesión y error al guardar.
5. Reusar `captureOfflineEpoch`, `isEpochCurrent`, mecanismos de cierre, `notifyOfflineCatalogChanged` e invalidación de memoria. Esquema incompatible: ignorar y repoblar, no borrar todo. Mantener legibilidad del formato anterior durante el piloto. No mezclar escritura de caché con confirmación de cola. Una venta activa conserva selección, líneas, métodos y aprobación; mostrar sólo diferencias para revisión A2/A5.

### Matriz de política por recurso

O = operador verificado y generación de sesión; T = tienda; S = sucursal; V = revisión del pedido B3. Todas las filas privadas exigen coincidencia de O, esquema compatible y acceso no revocado. Claves lógicas, no nombres nuevos de tablas. **F** = fallo técnico: conservar sólo copia elegible de la misma clave, con aviso y reintento; **R** = rechazo explícito: invalidar el alcance rechazado, no usar respaldo, seguir C2. En E0 se define la antigüedad y versión base de todas las filas.

|Etapa, recurso y clave|Fuente y persistencia|Cuándo sirve / completitud|Revalidación e invalidación|Fallo, rechazo y autoridad final|
|---|---|---|---|---|
|E1 catálogo O/T/generación|Páginas de `getPosOfflineCatalogAction` → IndexedDB y `catalog-memory`|Última generación completa compatible; parcial sólo orientativa|Precarga, modificación y reconexión; invalidar memoria al promover|F sin declarar inexistencia; R; catálogo remoto|
|E1 búsqueda O/T/S/texto normalizado/límite|Catálogo y resultado en memoria, no guardar consultas|Coincidencias de la revisión activa, stock bruto marcado|Por consulta, debounce sólo para red; editar invalida antes del timer|F/R; `searchPosProductsAction` y selección B2|
|E1 código O/T/S/captura|Índice local en memoria y catálogo|Sólo coincidencia inequívoca de la tienda|Por lectura; vaciado o cambio de operación cancela|F marcar incertidumbre, R; `getVariantByBarcodeAction` y B1–B2|
|E1 imagen URL y variante permitida|Cache Storage de imágenes del worker|Respuesta admitida, no asociar a variante distinta|Revalidación de imágenes existente, cambio de URL y expulsión|F marcador; no rescatar acceso rechazado; origen de imagen|
|E1 Top O/T|Snapshot Top y estado de widget|Lista propia fechada, montaje diferido|Al habilitar y tras venta según límite actual; cambio T invalida vista|F/R; `getTopProductsAction`|
|E2 tiendas O, ajustes generales O/T|`readPosStartupSnapshot` y `posStores` en IndexedDB|Listado propio y campos válidos; vacío local no demuestra baja|Inicio y acceso; actualizar objeto por ID, invalidar tienda retirada|F/R; `getPosStartupAction`|
|E2 sucursales O/T|Sección de `posStoreData` en IndexedDB|Sólo sección completa propia, sin turno inferido|Inicio, cambio y reintento; invalidar métodos si sale S|F/R; `getPosStoreDataAction`|
|E2 selección O/T/S|Memoria de preferencias existente|Candidata válida contra listas y turno, nunca permiso|Arranque y elección; invalidar retirada, no adoptar otra tienda con copia|F/R; elección vigente bajo reglas C2|
|E3 documento O/idioma/ruta/build|HTML permitido en Cache Storage|Sólo si pasa elegibilidad E3, nunca sesión caduca|Navegación, revocación, salida y cambio de build|F sólo si elegible; R/redirect prevalecen; servidor y `PrivateShell`|
|E4 configuración de checkout O/T|Snapshot de ajustes y estado de inicio|Ajustes completos fechados, distinguir null de cero|Antes de decisión relevante y al cambiar tienda, mínimo o permiso|F/R; ajustes remotos y A5|
|E4 medios y recargos O/T/S|`readPosMethodsSnapshot` y memoria|Filas propias con clave personalizada; lista vacía válida no habilita|Intención/apertura si falta vigencia y al reconectar; invalidar S|F según alternativa existente, R; servidor y A4|
|E4 stock O/T/S/V y retiro|Stock bruto de catálogo, consulta en memoria|Sólo orientativo hasta disponibilidad por destino|Cambio de líneas, retiro, venta y sincronización|F desconocido, R; servidor de inventario y B3|
|E4 precios, promos e impuestos O/T/S/V|Lista y ajustes guardados; cotización en memoria|Estimación etiquetada; sin campaña local no inferir ausencia|Cambio de carrito, vigencia o ajustes; validar importe antes de cobro|F estimación según reglas offline, R; `previewPosCartAction` y transacción|
|E4 envío O/T/S/V/modalidad/destino|Cotización en memoria del mismo destino|Sólo flete de igual revisión; desconocido no es gratuito|Destino, tarifa o umbral cambiado descarta el flete|F/R; cotización remota y A5|
|E4 número O/T|`nextSaleNumber` opcional en snapshot|Provisional u oculto, nunca reservar mediante incremento|Tras alta, sincronización o cambio de tienda|F/R; número de la orden confirmada|
|E4 últimas ventas O/T/turno|Acciones y memoria del widget/panel|Filas de igual ámbito, no `recentSynced` como historial|Abrir, refrescar, cambiar turno y `POS_SALE_COMPLETED_EVENT`|F/R según D3; servidor|
|E4 turno O/T/referencia|Registro de dispositivo más operaciones pendientes existentes|Indicador conciliable; no inferir caja desactivada por ausencia|Semilla remota, apertura, cierre, conflicto y reconexión|F según política vigente de caja, R; servidor más operaciones locales sin resolver|
|Frontera: MP O/T/fila/pago|Sólo confirmación externa; sin caché de aprobación|Ninguna copia aprueba|Consultar por intento; invalidar asociación errónea|F no confirmado, R detener; proveedor y verificación A1|
|Frontera: ventas, movimientos y cierre O/T/referencia|Sin caché de escritura. `lanzate_pos` sólo para pendientes admitidos|Pendiente durable no equivale a confirmación|Sincronizador actual, nunca SWR de una mutación|F conservar intento, R corregir; cola para pendientes y servidor para resultados|

### E1 · Catálogo sin doble agregado

`run-offline-preload.ts` escribe páginas antes del indicador final; `readCatalogByStore` filtra por propietario pero no garantiza una generación completa. No usar una marca anterior para declarar completa una recarga parcial. Preparar páginas por generación aparte; validar fin, tienda y conteo antes de cambiar el puntero activo con la condición de E0. Conservar la última completa si se corta una página o falta cuota. Si no es viable mantener dos generaciones, no activar renovación parcial como completa. Medir espacio y prever lectura compatible para reversión.

`searchOfflineCatalog` no trae campañas ni disponibilidad real de lotes. Mostrar coincidencias de inmediato, aun si la red sigue buscando. Si el remoto reordena mantener variante por ID; si la retira, avisar y revisar, no cambiarla. Ausencia parcial o código ambiguo esperan confirmación o muestran «sin verificar». La respuesta de red concilia la captura B2; no agrega nuevamente ni modifica otra venta. No adelantar Top ni bloquear la grilla por él. Conservar `handleImage` y su política actual.

### E2 · Inicio sin cambiar la tienda del vendedor

Reusar `PosStartupProvider`, carga agrupada y `usePosSelectionSync`. Leer lista y tienda recordada; si `readPosStartupSnapshot` devuelve otra candidata, no adoptarla en silencio. Mostrar sólo secciones verificables. `read-pos-snapshots.ts` exige hoy sucursales y ajustes para reconstruir tienda; si falta una parte, usar lectura válida aislada o seguir por red, no simular estado completo. Conservar fecha por sección también tras `reloadBranches` o `refreshCheckoutData`. No disparar pedido duplicado al seleccionar la tienda ya entregada por arranque. Acceso revocado o logout: detener publicación, limpiar datos del alcance por mecanismos existentes y mantener pendientes separados. En reconexión aplicar C2, no reiniciar formulario ni elegir sucursal por orden de llegada.

### E3 · Navegación independiente de IndexedDB

`app/[locale]/(private)/new-sale/page.tsx` monta `PosPage` dentro del layout privado. `PrivateShell` espera sesión y otras decisiones antes de hidratar. `classifyRequest` excluye no GET, otro origen y RSC; `documentCacheKey` conserva idioma pero no incluye propietario ni build. `readOwner` en el worker indica el último propietario guardado, no demuestra por sí solo quién navega ahora. `handleAllowedDocument` compite contra 6 s, mantiene solicitud tardía y usa copia al fallar. No cambiar el temporizador global como sustituto del diseño.

|Entrada o ruta permitida por idioma|Política propuesta|
|---|---|
|Primera visita sin control del worker|Red y layout actuales; preparar copias sólo tras identidad comprobada. Sin promesa de apertura offline en frío.|
|Entrada directa o recarga controlada `/{locale}/new-sale`|Priorizar documento elegible, consultar red en paralelo y usar respuesta válida en próxima navegación. Si no se prueba aislamiento, cáscara neutra sin datos privados ni estado de sesión incrustado o red primero.|
|Navegación interna de Next|No interceptar payload RSC, prefetch ni server actions. Aprovechar E1/E2 al montar; medir por separado.|
|`/{locale}/dashboard`|Mantener red primero; respaldo sólo bajo la misma elegibilidad.|
|`/{locale}/stores/{subdomain}/operations`|Mantener red primero y verificar tienda y acceso antes del respaldo.|
|`/{locale}/stores/{subdomain}` inicio de empleado|Red primero; respetar redirección del dueño. No usar una copia de otro rol como sustituto.|

**Elegibilidad privada, también para fallback:** documento completo cacheable, misma ruta permitida sin parámetros que cambien el contenido, idioma, propietario actual verificable y contexto de acceso al día, misma generación de sesión y build con recursos compatibles. Rechazar marca ausente, vencida, inválida o en limpieza. Sin evidencia de vigencia para una navegación nueva, no servir HTML personalizado anticipado. No incluir información privada en una cáscara neutra. No ampliar rutas a tienda pública, API, POST, acciones ni RSC. Preservar manejo de estáticos e imágenes existentes y pantalla offline por idioma.

Cuando la red gana, respetar redirects y rechazos sin guardarlos. Tras servir copia, `waitUntil` mantiene la consulta; una respuesta tardía de acceso inválido retira la copia y notifica al cliente para bloquear la operación según C, no reemplaza el documento ya entregado ni recarga una venta activa. Mostrar procedencia vía `GET_SERVE_INFO` separada de la fecha de datos. Verificar generación antes de publicar y en `SET_OWNER`, `DELETE_DOCS`, `CLEAR_DOCS` y cambio de build. Si no hay copia apta, mantener red pendiente y, al fallar, pantalla offline neutra; nunca HTML ajeno. Cambiar fuentes, no el worker generado.

### E4 · Lecturas comerciales sin efectos contables

Respetar A1–A5, B3 y C2. Publicar primero medios aplicables y ajustes conocidos; `ensureFresh` deduplica intención, apertura y reconexión. Una lista denegada no se conserva por tratarse de una actualización silenciosa. No editar pagos al refrescar. Un total local no basta para autorizar un cobro online. Si la cotización cambia, informar diferencia, conservar el reparto y exigir revisión; si falta red, mantener las excepciones del flujo offline actual y las advertencias al sincronizar.

`useMyCashShift` consume semilla una vez por tienda. La copia de sucursales no incluye turno: no consumir la semilla remota con un null provisional. Distinguir revisión de semilla y referencia consultada; reconciliar una vez con apertura local, cierre en cola y posible conflicto. No supeditar el refresco del turno a que desaparezca el último `savedAt` ajeno. Respetar bloqueo obligatorio. Tras venta o sincronización invalidar stock afectado, número e historial; no reenviar la venta por refrescar.

### E5 · Medición, piloto y reversión

Antes de activar, fijar equipo, navegador, build comparable, catálogo, sucursal, operador, turno, perfiles de red/CPU y cantidad de repeticiones iguales por variante. Registrar por separado visita fría sin control, recarga controlada y transición interna. Desde inicio de navegación medir documento disponible, buscador que acepta entrada, primera fila útil, primera incorporación y Cobrar habilitado con el mismo guion. Separar confirmación económica. Informar muestra, mediana y p95 cuando haya suficientes repeticiones, aciertos, origen, fallos y número de solicitudes sin datos personales. No hay tiempos de referencia medidos en esta entrega.

Con copia útil y red demorada, observar la pantalla **antes** de liberar la promesa y después. Exigir mejora repetible en caliente y sin espera local adicional en frío. Bloquear promoción ante cualquier pérdida, duplicado, exposición cruzada, sustitución manual o aprobación local. Desplegar por recurso y por ruta con interruptores independientes. Probar cada cambio primero en grupo limitado. Si falla, detener nuevas lecturas anticipadas del recurso, invalidar respuestas en vuelo y volver a red primero con respaldo admisible. Para navegación, publicar política anterior compatible para la próxima navegación sin recargar ni desregistrar de golpe. No borrar almacenes, degradar garantías A–C, frenar sincronización ni reenviar ventas. Conservar lectura de formatos previos durante la transición.

#### QA del usuario · escenarios del apartado 10

En entorno de prueba, alternar dueño y empleado con permisos aplicables. Para cada fila anotar estado inicial, orden de respuestas, resultado real y evidencia. Los números son casos de QA, no hallazgos nuevos.

|Caso|Precondición|Pasos|Resultado esperado|
|---|---|---|---|
|01|Perfil nuevo, red disponible|Abrir POS sin worker y buscar|Inicio remoto, sin tienda falsa; prepara copia válida|
|02|Copia válida, red rápida|Recargar y dejar ganar a la red|El dato nuevo no retrocede al llegar el local|
|03|Copia válida, red lenta|Demorar respuesta y buscar|Datos elegibles visibles antes de responder; actualización sin perder foco|
|04|Copias y navegación elegibles, sin red|Abrir y armar pedido|Fecha visible y estimación; sin copia apta, recuperación neutra|
|05|Edición de pago sin red|Reconectar mientras se cambia importe|Conservar filas y señalar diferencias|
|06|Dos tiendas, carrito activo|Pedir cambio, cancelar y luego aceptar si es seguro|Cancelar conserva; aceptar no traslada líneas ni cliente|
|07|Sucursales con distinto stock|Cambiar A→B→A e invertir respuestas|Sólo vale la última revisión|
|08|Resumen abierto, precio cambiado|Liberar cotización fresca|Diferencia y revisión antes de enviar|
|09|Lector y stock suficiente|Dos capturas iguales y revalidación tardía|Dos unidades y no cuatro|
|10|Catálogo físico y digital|Armar por separado y luego mixto|Límites, email y entrega según composición|
|11|Métodos permitidos|Cobrar efectivo, tarjeta y combinación|Neto, vuelto y filas coinciden con venta|
|12|Promoción, seña y recargo configurados|Cambiar vigencia al reservar|Revisar saldo sin pisar seña editada|
|13|MP de prueba|Aprobar QR, cerrar y retomar|Sólo aprobación externa; un pago y una venta|
|14|Dos destinos habilitados|Alternar entrega y retiro|Stock y flete del destino real|
|15|Sin caja, opcional y obligatoria|Abrir POS con y sin turno donde corresponda|Respeta restricciones sin inferir caja desactivada|
|16|Caja habilitada sin red|Abrir, vender, mover, cerrar y reconectar|Orden y referencias conservados, contabilización única|
|17|Envío aceptado, respuesta interrumpida|Reabrir y reintentar|Misma referencia, no segundo cobro|
|18|Pendientes y dos pestañas|Recuperar conexión y reintentar|Una orden por intento, revisión visible si corresponde|
|19|Escritorio, teléfono y tableta|Navegar, buscar, agregar y abrir cobro|Acciones accesibles por dispositivo, sin duplicados|
|Extra: parcial|Precarga cortada y copia antigua|Buscar un faltante y recuperar red|No declarar inexistente; promover sólo generación completa|
|Extra: compartido|Dos operadores e idiomas|Cerrar sesión con lectura pendiente, cambiar usuario y recargar|Sin HTML, filas o cola ajenos ni resurrección tardía|
|Extra: reversión|Pendiente válido y nueva política activa|Desactivar cada capa y reconectar|Respaldo anterior operativo y una sola sincronización|
|Extra: almacenamiento|Cuota agotada o lectura bloqueada|Abrir con red, luego simular fallo de guardado de venta|La red no espera al disco; no limpiar ni anunciar venta guardada|

## 4. Datos, permisos e interfaz

Conservar IndexedDB `lanzate_offline` para copias, `lanzate_pos` para ventas y operaciones de caja pendientes y Cache Storage para documentos y recursos permitidos. Las revisiones propuestas son metadatos locales compatibles, no autorización ni estado del pago. Mostrar origen, fecha y diferencias sin bloquear búsqueda por un refresco secundario. Mantener el alcance de `can_create_orders` y las validaciones de tienda en las acciones. No ampliar permisos ni proponer migración del servidor. Si falta una confirmación, mostrar el estado real en vez de anticipar éxito.

## 5. Riesgos y coordinación

¿Qué vigencia máxima se acepta para mostrar HTML privado? Sin una vigencia positiva definida y verificable, mantener red primero o una cáscara neutra; no habilitar HTML privado anticipado. Habilitar por recurso y ruta de forma independiente. No sumar una biblioteca de caché ni reducir simplemente el tiempo de espera.

Antes de implementar, acordar entre Arturo y Horacio el orden de edición de `sw-handlers.ts`, `run-offline-preload.ts`, los adaptadores de almacenamiento, contextos de inicio y medios; coordinar cambios de build y revisión de retención. Comparar [hoja de ruta](../../branch-plan.md) y cambios concurrentes antes de cada etapa. No reabrir el [arranque agrupado](../2026-12-01-pos-new-sale-fast-load/spec.md), la [PWA](../2026-12-05-offline-pwa-compliance/spec.md) ni [cajas](../2026-11-10-cajas/spec.md): se conservan las acciones por sección, el soporte sin red y los tres modos de turno. La [auditoría offline](../../audits/offline-pwa.md) es antecedente, no evidencia de QA de estas etapas.

## 6. Estimación y verificación

Estimación orientativa de desarrollo y pruebas por entrega, sin tiempo de decisiones, revisión externa ni QA del usuario:

|Etapa|Esfuerzo y motivo|
|---|---|
|E0|2–3 días por carreras entre pestañas|
|E1|2–3 días por páginas y lectores|
|E2|2 días por secciones parciales|
|E3|2–4 días por elegibilidad, build y rutas|
|E4|2–3 días por turno y cotización|
|E5|2 días para medición y comparación, más QA del usuario|

[Matriz general y trazabilidad](../2026-12-17-pos-checkout-integrity/spec.md#trazabilidad). Las referencias a etapas posteriores son consumidores, no dependencias inversas.
