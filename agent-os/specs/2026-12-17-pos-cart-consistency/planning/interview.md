# Entrevista: B · Carrito consistente por cualquier entrada

## Pedido recibido

[Texto original](initial-idea.md). El usuario pidió vender rápido en mostrador, detectar errores de flujo y arquitectura, priorizarlos y estudiar lectura local antes de refrescar desde Supabase. No reportó haber reproducido cada hallazgo.

## Aclaración de alcance

Tema consultado: alcance de Cache First. Respuesta consignada por el plan aportado: **opción C**, navegación con Service Worker **y** datos POS con IndexedDB. Es una síntesis: no hay transcripción literal de esa pregunta y respuesta en el intercambio disponible. No implica aprobar cada sugerencia del informe. La instrucción posterior pide ejecutar el plan documental, no implementar la aplicación. No hubo otra ronda disponible.

## Contraste para B

`usePosCart` conserva la marca digital y limita unidades. `usePosBarcodeHandler` encola cadenas, incrementa y arma otra línea sin esa marca. `usePosProductSearch` retiene resultados durante la espera. La página selecciona por índice y aplica stock por variante. `usePosCartPricing` avanza la secuencia al enviar, no al editar.

**Sugerencia del análisis, no respuesta del usuario:** Antes de confirmar, indicar que quedan lecturas pendientes y permitir esperar o cancelarlas explícitamente.

**Pendiente de producto:** ¿Conviene conservar la consulta al no poder incorporar una variante? Recomendación: conservarla con el motivo, sin elegir otra por cuenta propia. No se vuelve a preguntar por las dos capas ya definidas.
