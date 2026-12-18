# Spec: C · Operación, contexto y sesión

17/12/2026 · Diseño para revisar. [Requisitos](planning/requirements.md) · [Tareas](tasks.md)

[A · pos-checkout-integrity](../2026-12-17-pos-checkout-integrity/spec.md) · [B · pos-cart-consistency](../2026-12-17-pos-cart-consistency/spec.md) · [C · pos-operation-context](../2026-12-17-pos-operation-context/spec.md) · [D · pos-counter-ux](../2026-12-17-pos-counter-ux/spec.md) · [E · offline-cache-first](../2026-12-17-offline-cache-first/spec.md)

## 1. Resumen y alcance

P1 06, 15–17. Separar continuidad del pedido, disponibilidad de tienda y atribución de cada pendiente, aplicando A y B.

**Fuera de alcance:** Invertir la política de carga, crear una cola de respaldo, asignar registros históricos en bloque o modificar reglas económicas.

## 2. Estado del código de partida

`PosCheckoutProvider` sobrevive al cierre, pero `handleCheckout` sólo reemplaza parte de los valores. `PosStartupProvider` distingue `empty` y `error`; la página no ofrece la misma recuperación para ambos. `getQueueOwnerId` puede devolver null y el formulario guarda `unknown`, valor tratado como no asignado por `selectSyncCandidates`. Lectura estática sobre `31d6b44`; los recorridos con latencia son hipótesis verificables, no resultados de navegador. Las rutas abreviadas se resuelven en el inventario por etapa de [tareas](tasks.md).

En `pos-startup-context.tsx:150–247` revisar las salidas de `loadStartup` y la rama que conserva la tienda seleccionada. `use-pos-selection-sync.ts:45–82` resuelve la sucursal. Contrastar `pos-checkout-form-content.tsx:307–320` con `select-sync-candidates.ts:28–40` y `use-offline-order-sync.ts:61–65,285–300`.

## 3. Diseño, decisiones y alternativas

### C1 · Qué sobrevive

|Datos|Volver del cobro al mismo pedido|Abandono seguro o última línea|Éxito o cola durable → nueva venta|
|---|---|---|---|
|Líneas, cantidades, cliente, teléfono, email, dirección, notas, fecha|Conservar|Limpiar|Limpiar sólo la operación resuelta|
|Modalidad, retiro, modo, pagos y señas|Conservar revisión, no reinicializar al abrir|Restablecer predeterminados vigentes|Nueva propuesta, nunca copiar pago previo|
|Consulta, selección y foco|Restaurar si aún es válida|Invalidar lecturas B2 y selección|Foco en buscador disponible|
|Identidad de intento y pago externo|Mantener con A3|Prohibir si hay cobro o envío incierto|Cerrar vínculo del borrador, conservarlo en pendiente u orden|
|Operador, tienda, sucursal y turno|Conservar si válidos|No borrar preferencias por vaciar|Revalidar ámbito antes de operar|

Distinguir cierre visual de abandono explícito. Una acción de deshacer propuesta en D sólo puede suspender brevemente un vaciado sin abandonar el ámbito; al empezar otra venta vence la restauración. Abandono definitivo limpia también esa copia en memoria. Al cambiar de tienda con carrito pedir confirmación y respetar cancelación; si existe pago, resolver antes según A1. Cambio de sucursal válido en la misma tienda conserva líneas, invalida precios, retiro inválido, stock y medios; nunca trasladar un cobro.

### C2 · Arranque y recuperación por sección

|Resultado|Presentación y acción|
|---|---|
|`loading`|No confundir con cero tiendas. Invalidar inmediatamente sucursal de otro ámbito; indicar qué falta para cobrar.|
|`ready` con lista vacía confirmada|Sólo aquí ofrecer flujo real de alta si corresponde (`CreateStoreButtonGate`), no `/stores/new`. Si faltan sucursales, explicar cómo habilitarlas.|
|Falta de respuesta y copia propia admisible|Mantener estrategia vigente de respaldo con fecha; respetar límites de operación sin conexión.|
|`empty` sin copia ni red|Sin datos en el dispositivo; reintentar inicio y escuchar reconexión.|
|`error`, `dataError` o fallo parcial recuperable|Mantener secciones buenas del mismo ámbito. Reintentar sólo sección fallida o arranque si no hay tienda; no simular alta.|
|Denegación explícita|Retirar selección y datos afectados de la vista, detener confirmación y recuperar acceso. No migrar la operación a otra tienda ni borrar cola.|
|Medios|Separar `loading`, `error`, `offline`, `ready` vacío y no vacío. Reintentar por sucursal. Carga no autoriza cobro; respetar alternativa offline definida y evaluación A5.|

`reloadStartup`, `reloadBranches` y recarga de medios deben resolver el error real; si `storeData.status` sigue en error, recargar el conjunto en vez de marcar sólo sucursales. Si no hay revalidación exitosa, no indicar recuperación. Al reconectar actualizar objeto por ID, incluso manteniendo la misma tienda. Revisar configuración, turno y sucursales. Prioridad: turno válido, elección actual válida, recordada, principal. Si el turno impone otra sucursal con carrito o desaparece la elegida, detener y explicar antes de continuar; no reasignar. Aplicar B3 y A2 a diferencias de mínimo, impuestos o entrega. Descartar respuestas anteriores al cambio de ámbito.

### C3 · Operador desconocido no es operador compartido

Resolver antes del primer cobro (incluido QR) y verificar antes de `enqueuePendingOrder`; exigir que coincida con el operador y tienda del intento. Sin identidad fiable impedir nuevos cobros y ofrecer recuperar sesión del mismo operador. Si ya hubo pago, mantener intento protegido, avisar que falta registro y permitir continuar sólo al restablecer identidad; no mostrar éxito ni repetir pago. Si la aplicación se cierra sin persistencia no hay garantía de recuperación: no habilitar ese recorrido hasta acordar conciliación asistida. No sustituir operador por quien esté conectado al reintentar.

Conservar registros históricos sin propietario, no mostrarlos como propios ni sincronizarlos por comodín. Alinear visibilidad, selección, reintento manual y automático. Mantener bloqueo de sincronización, orden turno→venta→cierre, referencias y reintentos existentes para pendientes válidos. No confundir cola durable con copia eliminable.

## 4. Datos, permisos e interfaz

No persistir automáticamente cliente ni borradores en otra base. El propietario de la cola no se deduce de la tienda. Presentar estados recuperables, conservar la cola y evitar exponer una operación a otro usuario. Mantener el alcance de `can_create_orders` y las validaciones de tienda en las acciones. No ampliar permisos ni proponer migración del servidor. Si falta una confirmación, mostrar el estado real en vez de anticipar éxito.

## 5. Riesgos y coordinación

¿Cómo resolver un cobro ya recibido si el operador no se puede verificar? Hasta definir la vía asistida, no admitir cobros nuevos en ese estado ni reasignar históricos. Separar los pendientes sin atribución de la sincronización automática hasta una revisión explícita.

Antes de implementar, acordar entre Arturo y Horacio el orden de edición de `pos-startup-context.tsx`, `pos-page-content.tsx`, formulario y sincronización offline; entregar a E las transiciones ya probadas. Comparar [hoja de ruta](../../branch-plan.md) y cambios concurrentes antes de cada etapa. No reabrir el [arranque agrupado](../2026-12-01-pos-new-sale-fast-load/spec.md), la [PWA](../2026-12-05-offline-pwa-compliance/spec.md) ni [cajas](../2026-11-10-cajas/spec.md): se conservan las acciones por sección, el soporte sin red y los tres modos de turno. La [auditoría offline](../../audits/offline-pwa.md) es antecedente, no evidencia de QA de estas etapas.

## 6. Estimación y verificación

Estimación orientativa de desarrollo y pruebas por entrega, sin tiempo de decisiones, revisión externa ni QA del usuario:

|Etapa|Esfuerzo y motivo|
|---|---|
|C1|1–2 días por transiciones compartidas|
|C2|2 días por errores parciales y reconexión|
|C3|2 días por relevo y cola histórica|

[Matriz general y trazabilidad](../2026-12-17-pos-checkout-integrity/spec.md#trazabilidad). Las referencias a etapas posteriores son consumidores, no dependencias inversas.
