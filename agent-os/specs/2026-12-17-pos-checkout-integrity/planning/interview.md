# Entrevista: A · Integridad del cobro y registro único

## Pedido recibido

[Texto original](initial-idea.md). El usuario pidió vender rápido en mostrador, detectar errores de flujo y arquitectura, priorizarlos y estudiar lectura local antes de refrescar desde Supabase. No reportó haber reproducido cada hallazgo.

## Aclaración de alcance

Tema consultado: alcance de Cache First. Respuesta consignada por el plan aportado: **opción C**, navegación con Service Worker **y** datos POS con IndexedDB. Es una síntesis: no hay transcripción literal de esa pregunta y respuesta en el intercambio disponible. No implica aprobar cada sugerencia del informe. La instrucción posterior pide ejecutar el plan documental, no implementar la aplicación. No hubo otra ronda disponible.

## Contraste para A

`MpDynamicQrBlock` informa aprobación y llama `onClearCart`; `CheckoutSingleStep` la pasa hasta `PosPageContentInner`, donde sólo vacía líneas. En `PosCheckoutFormContent` se propaga el pago a todas las filas MP, se crea `clientReferenceId` al montar y se espera `enqueuePendingOrder` antes de limpiar. `createPosOrderService` ya busca por tienda y referencia. No hay duplicación demostrada.

**Sugerencia del análisis, no respuesta del usuario:** Si no se puede distinguir qué fila recibió un QR, permitir sólo un QR en curso hasta resolverlo.

**Pendiente de producto:** ¿Debe admitirse más de un QR simultáneo por venta? No activar esa posibilidad sin conciliación individual. No se vuelve a preguntar por las dos capas ya definidas.
