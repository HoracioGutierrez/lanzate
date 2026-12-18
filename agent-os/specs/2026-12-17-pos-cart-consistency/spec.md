# Spec: B · Carrito consistente por cualquier entrada

17/12/2026 · Diseño para revisar. [Requisitos](planning/requirements.md) · [Tareas](tasks.md)

[A · pos-checkout-integrity](../2026-12-17-pos-checkout-integrity/spec.md) · [B · pos-cart-consistency](../2026-12-17-pos-cart-consistency/spec.md) · [C · pos-operation-context](../2026-12-17-pos-operation-context/spec.md) · [D · pos-counter-ux](../2026-12-17-pos-counter-ux/spec.md) · [E · offline-cache-first](../2026-12-17-offline-cache-first/spec.md)

## 1. Resumen y alcance

P1 07–11. Misma variante, reglas y vigencia para todas las entradas, reutilizando operación e intento de A.

**Fuera de alcance:** Cambiar orden de lectura local/remota, definir nuevos descuentos, cambiar deducción de lotes o implementar el ciclo de sesión.

## 2. Estado del código de partida

`usePosCart` conserva la marca digital y limita unidades. `usePosBarcodeHandler` encola cadenas, incrementa y arma otra línea sin esa marca. `usePosProductSearch` retiene resultados durante la espera. La página selecciona por índice y aplica stock por variante. `usePosCartPricing` avanza la secuencia al enviar, no al editar. Lectura estática sobre `31d6b44`; los recorridos con latencia son hipótesis verificables, no resultados de navegador. Las rutas abreviadas se resuelven en el inventario por etapa de [tareas](tasks.md).

Comparar `use-pos-cart.ts:59–99` con `use-pos-barcode-handler.ts:82–136`. El lector ya serializa códigos; falta vincularlos a la operación. El contador de `use-pos-product-search.ts:34–58` descarta respuestas tardías, no filas ya visibles. Contrastar `pos-page-content.tsx:220–248,359–371` con `use-pickup-branch-stock.ts:23–59` y `use-pos-cart-pricing.ts:55–106`.

## 3. Diseño, decisiones y alternativas

### B1 · Una única modificación del carrito

`PosTopProducts` carga el nombre en la búsqueda, no agrega directamente. Grilla, Enter y resultados desde Top entregan la variante elegida. Cámara y pistola resuelven el código y entregan la misma forma de variante. `+` y alta repetida evalúan el mismo máximo sobre el último carrito, no sobre una captura previa. Un comando puro devuelve carrito resultante y motivo. Aplicarlo en serie; el hook muestra el aviso una sola vez, fuera de la actualización de estado. No replicar el armado en el lector.

Mantener IDs, etiquetas, precio, campaña, imagen, costo disponible, `isDigital`, inventario y origen. Digital: una unidad por variante y pedir email incluso en mixtos. Físico controlado: disponibilidad de la sucursal efectiva, no la suma de otras; mantener aviso de vencimiento y aprobación específica en A5. Sin control no inventar máximo. Stock guardado o agregado de tienda no acredita disponibilidad local ni impone un cero definitivo. Aplicar la política offline vigente. Exigir contexto válido y estado de caja compatible; no incorporar tras bloqueo o durante confirmación.

### B2 · Intención, no deduplicación por código

Identificar cada lectura al recibirla, antes de esperas, con secuencia de captura y generación de sesión, operación, tienda, sucursal y revisión de consulta cuando corresponda. Dos capturas físicas del mismo código son dos intenciones; dos resultados de una captura se aplican como máximo una vez. Mantener orden de captura. Si la consulta cambia, un código fallido viejo no la reemplaza. Cancelar pendientes al vaciar, abandonar o cambiar ámbito; en pase al cobro resolver o cancelar explícitamente antes de fijar contenido. Si cambia el turno durante la espera, volver a comprobar la habilitación.

Al editar texto invalidar la capacidad de seleccionar el resultado anterior sin esperar los 300 ms. Las filas se identifican por consulta normalizada, ámbito, generación y `variantId`. Conservar selección por identidad al reordenar; si desaparece, solicitar nueva elección. Sin selección explícita permitir sólo el resultado vigente que se marca visualmente. Una respuesta tardía tampoco mueve foco ni genera aviso de otra venta.

### B3 · Contrato compartido con confirmación y revalidación

|Recurso|Clave semántica adicional al ámbito de B2|Invalidación inmediata|
|---|---|---|
|Stock|Sucursal que entrega o retiro elegido, modalidad, variantes y revisión de cantidades|Cambio de destino, líneas, turno o revisión de inventario|
|Cotización|Productos, variantes y cantidades; modalidad efectiva, sucursal de cobro y retiro, destino/tarifa aplicable, impuesto, mínimo y vigencia de promociones|Edición, cambio de ajustes, expiración de campaña o vaciado|

No incluir datos personales completos en claves. Incrementar generación al invalidar, antes del debounce: A inicial no vale para el último A en A→B→A. Comprobar clave y generación tras cada espera, también al fallar. Calcular faltante incluso con stock positivo inferior a cantidad; no reducir cantidades sin consentimiento. No arrastrar flete ni error de otra clave. Separar estado desconocido, estimado y confirmado. Devolver clave, revisión, origen, líneas, totales, faltantes y diferencias. Sólo el resultado vigente puede proponer ajuste por A2 o invalidar el resumen A5; nunca reemplazar filas manuales. E consume el mismo contrato sin volver a agregar desde una revalidación.

## 4. Datos, permisos e interfaz

Metadatos de revisión en memoria, no cambios al pedido persistido. Los mensajes deben distinguir faltante, no verificado, lectura pendiente y artículo no encontrado. El servidor conserva autoridad de precio y stock. Mantener el alcance de `can_create_orders` y las validaciones de tienda en las acciones. No ampliar permisos ni proponer migración del servidor. Si falta una confirmación, mostrar el estado real en vez de anticipar éxito.

## 5. Riesgos y coordinación

¿Conviene conservar la consulta al no poder incorporar una variante? Recomendación: conservarla con el motivo, sin elegir otra por cuenta propia. Antes de confirmar, indicar que quedan lecturas pendientes y permitir esperar o cancelarlas explícitamente.

Antes de implementar, acordar entre Arturo y Horacio el orden de edición de `use-pos-cart.ts`, `use-pos-barcode-handler.ts`, `use-pos-cart-pricing.ts` y el bloque de stock de `pos-page-content.tsx`; A es dueño del cobro. Comparar [hoja de ruta](../../branch-plan.md) y cambios concurrentes antes de cada etapa. No reabrir el [arranque agrupado](../2026-12-01-pos-new-sale-fast-load/spec.md), la [PWA](../2026-12-05-offline-pwa-compliance/spec.md) ni [cajas](../2026-11-10-cajas/spec.md): se conservan las acciones por sección, el soporte sin red y los tres modos de turno. La [auditoría offline](../../audits/offline-pwa.md) es antecedente, no evidencia de QA de estas etapas.

## 6. Estimación y verificación

Estimación orientativa de desarrollo y pruebas por entrega, sin tiempo de decisiones, revisión externa ni QA del usuario:

|Etapa|Esfuerzo y motivo|
|---|---|
|B1|2 días por adaptación de canales|
|B2|1–2 días por ráfagas y foco|
|B3|2 días por destinos y campañas|

[Matriz general y trazabilidad](../2026-12-17-pos-checkout-integrity/spec.md#trazabilidad). Las referencias a etapas posteriores son consumidores, no dependencias inversas.
