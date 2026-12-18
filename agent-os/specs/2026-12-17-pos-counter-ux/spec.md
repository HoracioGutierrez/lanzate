# Spec: D · Venta rápida en mostrador

17/12/2026 · Diseño para revisar. [Requisitos](planning/requirements.md) · [Tareas](tasks.md)

[A · pos-checkout-integrity](../2026-12-17-pos-checkout-integrity/spec.md) · [B · pos-cart-consistency](../2026-12-17-pos-cart-consistency/spec.md) · [C · pos-operation-context](../2026-12-17-pos-operation-context/spec.md) · [D · pos-counter-ux](../2026-12-17-pos-counter-ux/spec.md) · [E · offline-cache-first](../2026-12-17-offline-cache-first/spec.md)

## 1. Resumen y alcance

Apartado 4 del informe: simplificar acciones, teclado, navegación y posventa sin duplicar las reglas de A–C. Las etiquetas de UX son locales.

**Fuera de alcance:** Construir descuentos, ventas en espera, agenda de clientes o un sistema de impresión; cambiar reglas de negocio o guardar historial offline.

## 2. Estado del código de partida

`PosToolbar` sólo habilita vaciar. `PosPageContentInner` monta dos búsquedas y mezcla umbrales de 768 y 1024 px. `usePosLastOrders` conserva filas en error; `MpPaymentsSection` oculta la sección al fallar. Son recorridos de código, no pruebas táctiles. Lectura estática sobre `31d6b44`; los recorridos con latencia son hipótesis verificables, no resultados de navegador. Las rutas abreviadas se resuelven en el inventario por etapa de [tareas](tasks.md).

Comparar `pos-toolbar.tsx:10–30` y `pos-checkout-footer.tsx:141–149` con `pos-page-content.tsx:266–284,321–336`. Revisar `pos-page-content.tsx:473–539` en ambos anchos y `pos-last-orders-drawer.tsx:32–56` junto a `use-pos-last-orders.ts:23–39` para distinguir resultados de fallas.

## 3. Diseño, decisiones y alternativas

### D1 · Acciones visibles y útiles

Cliente edita los datos del mismo pedido en `PosCheckoutProvider` sin iniciar un cobro ni reiniciar pagos. Cerrar devuelve el foco al disparador. Ocultar Descuento y Pausar en lugar de ofrecer controles sin salida; no crear las funciones. Vaciar y X sin líneas son inactivos. Si hay pago aprobado, A1 ofrece «Terminar venta»; durante envío manda A3. No recrear esa lógica en la barra. Seleccionar la misma tienda sólo cierra el selector. Mensaje y Reintentar pertenecen a C2.

Usar un único permiso de apertura en `PosCheckoutFooter` y tecla C: contexto y sucursal vigentes, líneas, caja, modalidad, mínimo y ausencia de bloqueo de edición. No exigir los campos que se completan dentro del diálogo. Mostrar el motivo o faltante. La decisión final pertenece a A5. Al iniciar pedido, sin elección explícita, aplicar `resolveBranchFulfillmentOptions` con el valor predeterminado si es válido; impedir que un refresco reemplace una decisión manual válida.

### D2 · Una búsqueda activa

Mantener una sola instancia con ubicación adaptable, sin duplicar listeners ni seleccionar el primer input oculto. `/` enfoca búsqueda visible fuera de edición; flechas y Enter usan el ID vigente de B2; Escape vuelve de selección a campo y luego cierra la búsqueda. El diálogo superior captura teclado y al cerrar devuelve foco. No vaciar, cobrar ni sumar detrás de cámara, selector, historial, pendientes, confirmaciones, éxito o caja. En móvil cerrar la superposición tras alta exitosa, no ante error. Si la columna de escritorio no se muestra, ofrecer acceso táctil a Últimas ventas también en pantalla completa. Probar 767, 768, 900, 1023 y 1024 px, rotación y teclado conectado.

### D3 · Actividad sin confusión de tiendas

Listas de resumen y panel ligadas al operador, tienda y contexto de turno. Separar estado de la petición en vuelo de la clave de los resultados. Al cambiar, retirar filas y enlaces inmediatamente; al fallar conservar sólo filas de la misma clave, con aviso y reintento. Al volver la red, confirmar la clave antes de publicar. Los movimientos recientes de MP distinguen carga, desconexión confirmada, error temporal y éxito vacío o con filas; una excepción no desmonta el panel. Restablecer estado tras recuperación. Nunca usar actividad reciente como pago aprobado.

### Alternativas opcionales, independientes

|Opción propuesta|Si se acepta|Si se excluye|
|---|---|---|
|Deshacer|Sólo vaciado sin pagos recibidos ni intento activo. Una copia efímera en memoria del mismo pedido, consumible una vez, vence por edición, nueva venta, cambio de contexto o salida. Revalidar stock y precio, no revivir códigos pendientes.|Confirmación explícita para vaciar con líneas. No crear historial persistido.|
|Ver carrito (n)|Acceso durante búsqueda móvil con líneas; cierra superposición sin perder cantidades y permite volver a buscar.|Mantener cierre al agregar y salida táctil de la búsqueda.|
|Ver/imprimir|Desde éxito con ID definitivo y permisos usar la ruta existente de impresión. Al enfocar la acción respetar activación y no interrumpirla por autocierre. Enter fuera de ella sigue con la siguiente venta.|Conservar salida rápida e historial. Nunca presentar recibo definitivo de un pendiente.|

## 4. Datos, permisos e interfaz

Reutilizar los campos del formulario y la navegación con idioma, sin persistir datos nuevos del cliente. Sólo mostrar acciones aplicables al operador. Mantener nombres accesibles, foco visible y traducciones en los dos idiomas. Mantener el alcance de `can_create_orders` y las validaciones de tienda en las acciones. No ampliar permisos ni proponer migración del servidor. Si falta una confirmación, mostrar el estado real en vez de anticipar éxito.

## 5. Riesgos y coordinación

¿Conviene mostrar los tres accesos opcionales en el mostrador real? Validarlos con cajeros antes de habilitarlos; no son requisitos para activar E. Evaluar por separado Deshacer, Ver carrito y Ver/imprimir. No condicionar lecturas rápidas a esas opciones.

Antes de implementar, acordar entre Arturo y Horacio el orden de edición de `pos-page-content.tsx`, barra, diálogos y traducciones compartidas. No modificar el hook de teclado global sin comprobar los demás consumidores. Comparar [hoja de ruta](../../branch-plan.md) y cambios concurrentes antes de cada etapa. No reabrir el [arranque agrupado](../2026-12-01-pos-new-sale-fast-load/spec.md), la [PWA](../2026-12-05-offline-pwa-compliance/spec.md) ni [cajas](../2026-11-10-cajas/spec.md): se conservan las acciones por sección, el soporte sin red y los tres modos de turno. La [auditoría offline](../../audits/offline-pwa.md) es antecedente, no evidencia de QA de estas etapas.

## 6. Estimación y verificación

Estimación orientativa de desarrollo y pruebas por entrega, sin tiempo de decisiones, revisión externa ni QA del usuario:

|Etapa|Esfuerzo y motivo|
|---|---|
|D1|1–2 días por edición compartida y atajos|
|D2|2 días por cambios de ancho y modales|
|D3|1–2 días por respuestas tardías y comprobante opcional|

[Matriz general y trazabilidad](../2026-12-17-pos-checkout-integrity/spec.md#trazabilidad). Las referencias a etapas posteriores son consumidores, no dependencias inversas.
