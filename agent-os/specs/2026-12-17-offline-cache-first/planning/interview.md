# Entrevista: E · Offline Cache First, opción C

## Pedido recibido

[Texto original](initial-idea.md). El usuario pidió vender rápido en mostrador, detectar errores de flujo y arquitectura, priorizarlos y estudiar lectura local antes de refrescar desde Supabase. No reportó haber reproducido cada hallazgo.

## Aclaración de alcance

Tema consultado: alcance de Cache First. Respuesta consignada por el plan aportado: **opción C**, navegación con Service Worker **y** datos POS con IndexedDB. Es una síntesis: no hay transcripción literal de esa pregunta y respuesta en el intercambio disponible. No implica aprobar cada sugerencia del informe. La instrucción posterior pide ejecutar el plan documental, no implementar la aplicación. No hubo otra ronda disponible.

## Contraste para E

`PosStartupProvider` espera `getPosStartupAction` antes de `readPosStartupSnapshot`; `usePosProductSearch` demora 300 ms y usa catálogo ante excepción. `handleAllowedDocument` prioriza red con umbral de 6 s; `handleImage` ya revalida en segundo plano. `saveSnapshot` fecha la escritura, no el inicio de la solicitud. Son mecanismos distintos.

**Sugerencia del análisis, no respuesta del usuario:** Habilitar por recurso y ruta de forma independiente. No sumar una biblioteca de caché ni reducir simplemente el tiempo de espera.

**Pendiente de producto:** ¿Qué vigencia máxima se acepta para mostrar HTML privado? Sin una vigencia positiva definida y verificable, mantener red primero o una cáscara neutra; no habilitar HTML privado anticipado. No se vuelve a preguntar por las dos capas ya definidas.
