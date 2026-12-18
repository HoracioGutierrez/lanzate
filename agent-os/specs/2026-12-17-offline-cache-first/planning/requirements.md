# Requisitos: E · Offline Cache First, opción C

[Origen y aclaraciones](interview.md) · [Diseño](../spec.md) · [Etapas](../tasks.md)

## Problema y decisiones

`PosStartupProvider` espera `getPosStartupAction` antes de `readPosStartupSnapshot`; `usePosProductSearch` demora 300 ms y usa catálogo ante excepción. `handleAllowedDocument` prioriza red con umbral de 6 s; `handleImage` ya revalida en segundo plano. `saveSnapshot` fecha la escritura, no el inicio de la solicitud. Son mecanismos distintos.

- ✅ Confirmado por el pedido y el plan: Lectura local primero en dos capas: navegación controlada por Service Worker y datos POS de IndexedDB. Mostrar lo elegible antes de la red, refrescar sin cambiar la venta. Activar después de validar A–C; D es el orden sugerido, no una dependencia.
- 💡 Propuesta, no aprobación: Habilitar por recurso y ruta de forma independiente. No sumar una biblioteca de caché ni reducir simplemente el tiempo de espera.
- ❓ Abierto: ¿Qué vigencia máxima se acepta para mostrar HTML privado? Sin una vigencia positiva definida y verificable, mantener red primero o una cáscara neutra; no habilitar HTML privado anticipado.

## Historias y requisitos numerados

Los siguientes son criterios de diseño a revisar, no resultados de QA. Las variantes opcionales se validan sólo si se eligen.

### R-E0 · Medición y escritores

Como responsable quiero comparar estrategias sin perder información reciente.

**Criterio observable:** La copia válida puede ganar; la red y la revisión más nuevas no retroceden en memoria ni disco.

### R-E1 · Catálogo y consultas

Como vendedor quiero buscar y escanear antes de esperar al servidor.

**Criterio observable:** Un acierto local es usable antes de red y una revalidación nunca vuelve a agregar.

### R-E2 · Inicio y selección

Como operador quiero recuperar mi contexto sin saltos de tienda.

**Criterio observable:** Sólo la misma identidad y selección vigente reciben actualización sin descartar carrito.

### R-E3 · Navegación controlada

Como cajero quiero abrir la POS sin esperar HTML remoto cuando sea admisible.

**Criterio observable:** Sólo navegación permitida con contexto comprobable sirve copia anticipada; sin evidencia no hay HTML privado anticipado.

### R-E4 · Lecturas comerciales

Como vendedor quiero preparar el cobro pronto sin tomar estimaciones por importes definitivos.

**Criterio observable:** Al actualizar se revisa la diferencia y sólo el servidor confirma orden o pago externo.

### R-E5 · Aceptación integral y reversión

Como responsable quiero volver a red primero sin perder ventas.

**Criterio observable:** Matriz completa sin pérdidas ni cruces, mejora en caliente y sin espera serial en frío.

## Exclusiones

Reescribir pagos, carrito, turno o cola; cachear mutaciones, confirmaciones externas, API, RSC o tienda pública; editar el worker generado. E prueba contratos de A–C pero no los implementa.
