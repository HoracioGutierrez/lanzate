# Requisitos: C · Operación, contexto y sesión

[Origen y aclaraciones](interview.md) · [Diseño](../spec.md) · [Etapas](../tasks.md)

## Problema y decisiones

`PosCheckoutProvider` sobrevive al cierre, pero `handleCheckout` sólo reemplaza parte de los valores. `PosStartupProvider` distingue `empty` y `error`; la página no ofrece la misma recuperación para ambos. `getQueueOwnerId` puede devolver null y el formulario guarda `unknown`, valor tratado como no asignado por `selectSyncCandidates`.

- ✅ Confirmado por el pedido y el plan: P1 06, 15–17. Separar continuidad del pedido, disponibilidad de tienda y atribución de cada pendiente, aplicando A y B.
- 💡 Propuesta, no aprobación: Separar los pendientes sin atribución de la sincronización automática hasta una revisión explícita.
- ❓ Abierto: ¿Cómo resolver un cobro ya recibido si el operador no se puede verificar? Hasta definir la vía asistida, no admitir cobros nuevos en ese estado ni reasignar históricos.

## Historias y requisitos numerados

Los siguientes son criterios de diseño a revisar, no resultados de QA. Las variantes opcionales se validan sólo si se eligen.

### R-C1 · Ciclo del pedido (06)

Como vendedor quiero volver a editar sin arrastrar datos al próximo cliente.

**Criterio observable:** Volver conserva; iniciar otra venta no hereda datos, referencias ni selecciones.

### R-C2 · Inicio recuperable (15–16)

Como cajero quiero reintentar sin abandonar el pedido.

**Criterio observable:** La vista diferencia rechazo, fallo, vacío y falta de red; al recuperar conserva elecciones válidas y actualiza la tienda.

### R-C3 · Atribución de pendientes (17)

Como responsable de caja quiero que cada venta conserve su operador.

**Criterio observable:** Sin identidad no se anuncia éxito ni se sincronizan registros ajenos o sin atribución.

## Exclusiones

Invertir la política de carga, crear una cola de respaldo, asignar registros históricos en bloque o modificar reglas económicas.
