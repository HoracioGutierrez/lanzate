# Idea inicial (textual)

Quiero que leas todo el codigo relativo a la ruta de la POS "/new-sale".

Quiero encontrar todas las oportunidades de mejora y posibles errores de implementacion. Para eso quiero que busques cualquier cosa que te llame la atencion, comenzando con cuestiones basicas como botones que no llevan a ningun lado, botones que esten de mas, botones que falten para realizar alguna operacion, botones que no lleven a una logica o flujo correcto, flujos de datos incorrectos, componentes mal formados de acuerdo a la arquitectura del proyecto, etc.

Cuando los tengas quiero que los catalogues y les asignes una prioridad.

Luego vas avanzando por cada uno para ir revisando en profundidad el estado de cada item.

La idea es que la POS es la parte fundamental de la aplicacion y deberia serle util al usuario para poder vender en mostrador de manera rapida y facil y no perderse en el intento.

Por ultimo quiero revertir una desicion de producto en donde los datos no salen primero de la db offline de Cache del navegador para obtener una respuesta rapida y luego revalidar y refrescar con datos de la DB real de supabase, sino que esta implementado al reves, primero se pide a la DB y luego si se necesita se pide al Cache. Esto quiero darlo vuelta para darle mayor velocidad a la aplicacion, entonces quiero que analices la posibilidad de implementacion de este approach sin romper nada de lo construido al momento ni olvidar ningun punto de la POS para que al finalizar todo tenga sentido y sea funcional.

Pedido posterior: «Execute the plan based on the .agents_tmp/PLAN.md file.»

## Recorte documental E

Lectura local primero en dos capas: navegación controlada por Service Worker y datos POS de IndexedDB. Mostrar lo elegible antes de la red, refrescar sin cambiar la venta. Activar después de validar A–C; D es el orden sugerido, no una dependencia. Ver [entrevista](interview.md) y [requisitos](requirements.md).
