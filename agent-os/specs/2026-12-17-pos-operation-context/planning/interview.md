# Entrevista: C · Operación, contexto y sesión

## Pedido recibido

[Texto original](initial-idea.md). El usuario pidió vender rápido en mostrador, detectar errores de flujo y arquitectura, priorizarlos y estudiar lectura local antes de refrescar desde Supabase. No reportó haber reproducido cada hallazgo.

## Aclaración de alcance

Tema consultado: alcance de Cache First. Respuesta consignada por el plan aportado: **opción C**, navegación con Service Worker **y** datos POS con IndexedDB. Es una síntesis: no hay transcripción literal de esa pregunta y respuesta en el intercambio disponible. No implica aprobar cada sugerencia del informe. La instrucción posterior pide ejecutar el plan documental, no implementar la aplicación. No hubo otra ronda disponible.

## Contraste para C

`PosCheckoutProvider` sobrevive al cierre, pero `handleCheckout` sólo reemplaza parte de los valores. `PosStartupProvider` distingue `empty` y `error`; la página no ofrece la misma recuperación para ambos. `getQueueOwnerId` puede devolver null y el formulario guarda `unknown`, valor tratado como no asignado por `selectSyncCandidates`.

**Sugerencia del análisis, no respuesta del usuario:** Separar los pendientes sin atribución de la sincronización automática hasta una revisión explícita.

**Pendiente de producto:** ¿Cómo resolver un cobro ya recibido si el operador no se puede verificar? Hasta definir la vía asistida, no admitir cobros nuevos en ese estado ni reasignar históricos. No se vuelve a preguntar por las dos capas ya definidas.
