# Entrevista: D · Venta rápida en mostrador

## Pedido recibido

[Texto original](initial-idea.md). El usuario pidió vender rápido en mostrador, detectar errores de flujo y arquitectura, priorizarlos y estudiar lectura local antes de refrescar desde Supabase. No reportó haber reproducido cada hallazgo.

## Aclaración de alcance

Tema consultado: alcance de Cache First. Respuesta consignada por el plan aportado: **opción C**, navegación con Service Worker **y** datos POS con IndexedDB. Es una síntesis: no hay transcripción literal de esa pregunta y respuesta en el intercambio disponible. No implica aprobar cada sugerencia del informe. La instrucción posterior pide ejecutar el plan documental, no implementar la aplicación. No hubo otra ronda disponible.

## Contraste para D

`PosToolbar` sólo habilita vaciar. `PosPageContentInner` monta dos búsquedas y mezcla umbrales de 768 y 1024 px. `usePosLastOrders` conserva filas en error; `MpPaymentsSection` oculta la sección al fallar. Son recorridos de código, no pruebas táctiles.

**Sugerencia del análisis, no respuesta del usuario:** Evaluar por separado Deshacer, Ver carrito y Ver/imprimir. No condicionar lecturas rápidas a esas opciones.

**Pendiente de producto:** ¿Conviene mostrar los tres accesos opcionales en el mostrador real? Validarlos con cajeros antes de habilitarlos; no son requisitos para activar E. No se vuelve a preguntar por las dos capas ya definidas.
