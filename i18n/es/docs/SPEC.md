# Especificación de With Muse Camera

Este documento describe la forma terminada de With Muse Camera. No es un conjunto de órdenes para la Muse que lo lee. Enuncia los requisitos de pantalla, captura, vinculación, lenguas, y versión y actualizaciones. Los detalles de terminar la figura de acrílico están en `../../../docs/ACRYLIC-STAND.md` con muestras reales en `../../../assets/`.

## Composición de la pantalla

La pantalla es una sola columna: la vista de la cámara arriba, el panel de controles abajo. Sin banda de título ni logotipo.

- Vista de la cámara: el fondo es la imagen de la cámara, una foto elegida o un paisaje de muestra. La figura se sostiene como figura de acrílico. Sin banda de ayuda; arriba a la derecha, tres botones redondos (el engranaje de ajustes, el cambio de cámara frontal/trasera, y un marco con un punto central que restaura posición y tamaño). Pulsar restaurar muestra una línea que nombra lo que hizo y un anillo que se extiende desde sus pies, para que la pulsación reaccione visiblemente incluso en la posición inicial.
- Panel de controles: opciones de traje (figuras pequeñas con nombres en fila, marca roja en las novedades), un deslizador de tamaño, cambio foto/vídeo, elegir una foto, el disparador, invertir izquierda y derecha. Una línea de estado se sitúa bajo el panel.
- Ajustes: una hoja desde abajo. Elección de lengua (nueve, cada una nombrada en sí misma), actualización automática sí/no con su explicación, la versión, elección del armario vinculado, comprobar trajes nuevos ahora, la hora y el resultado de la última comprobación, volver a buscar espacios con trajes, cerrar.

No añadir pantallas extra. Añadir pantallas de estado o explicaciones no escritas en esta especificación no es la forma terminada.

## La figura de acrílico

La figura cumple la forma terminada de `ACRYLIC-STAND.md`. Los cinco puntos son todos obligatorios; faltar cualquiera no es la forma terminada.

1. Un recorte limpio, sin restos blancos ni banda de sombra entre los pies, bajo los pies o fuera del contorno.
2. Un margen de placa transparente troquelada alrededor del contorno (alrededor del 1 por ciento de la altura, azul pálido, opacidad de unos 0,28, unos 0,7 en el borde exterior).
3. Unos 0,3 milímetros de grosor de placa visible en todas partes (0,0075 de la altura). La pared lateral de la base es 2,1 veces eso y se lee más gruesa que la placa de la figura.
4. La base está detrás de los pies, y la parte de su borde que los solapa nunca se ve; solo se ve lo que sobresale más allá y delante de los pies. El orden de dibujo — pared lateral de la base, parte superior de la base, capas de grosor de la placa, margen de la placa, figura — es el mismo en pantalla, en fotos y en vídeo.
5. Figura y base se balancean juntas como una sola pieza (periodo de 1500 milisegundos, amplitud del 2,4 por ciento de la altura). El movimiento reescribe la posición desde el programa en cada fotograma, así que no se detiene con el ajuste de reducir movimiento del teléfono. La composición de foto y vídeo usa el mismo reloj y la misma curva.

## Manejo y captura

- Arrastrar para mover, pellizcar con dos dedos para tamaño, inclinación y movimiento, tocar para ir allí. En un ordenador la rueda del ratón cambia el tamaño. El deslizador de tamaño también.
- La cámara cambia entre frontal y trasera. La frontal se muestra en espejo, y las fotos y el vídeo mantienen la misma orientación.
- La ampliación se muestra según el aparato juzgado. Donde se entrega la capacidad de zoom, un deslizador fino de ampliación recorre el rango leído, con la ampliación actual mostrada en pequeño; el deslizador es lo bastante corto para no cubrir la columna de botones de la derecha. Donde no se entrega capacidad de zoom pero hay varias cámaras traseras, se muestra el cambio entre objetivo gran angular y estándar, con ampliación digital marcada como digital. Las ampliaciones que no se pueden usar no se muestran. La vista y la composición de foto y vídeo coinciden en ángulo. El pellizco sigue siendo para el tamaño, la inclinación y el movimiento de la figura, y no se usa para la ampliación.
- El apaisado se cambia a mano. Como en algunos entornos el apaisado no se entrega a la pantalla y no puede detectarse automáticamente, un botón cambia a la disposición apaisada y pulsarlo otra vez vuelve a vertical. Al cambiar, toda la pantalla gira para que el panel se lea en apaisado, pero la imagen de la cámara no gira. El fondo y la figura quedan derechos al sostener el teléfono de lado, y salen derechos también en las composiciones de foto y vídeo. No se muestra ningún mensaje que anuncie el cambio. Donde el apaisado se entrega, el cambio automático también funciona.
- Elegir una foto la convierte en fondo, con su orientación corregida.
- Una foto compone fondo y figura según el recorte de la pantalla y muestra una pantalla de resultado que se puede guardar. La guía de guardado se divide según el entorno.
- El vídeo es sin sonido, hasta un minuto. Mientras graba se muestran una marca roja y el tiempo transcurrido y la figura se puede mover. Cambiar de cámara y elegir una foto no están disponibles mientras graba, y la pantalla lo dice. Donde el vídeo no está disponible, la pantalla lo dice y las fotos siguen funcionando.
- Guardar se divide según el entorno. Donde la descarga funciona (Android y similares), el botón «Guardar» guarda directamente, y ni la foto ni el vídeo muestran la guía de pulsación larga, porque en Android no aparecieron opciones de pulsación larga. La división no depende de si se puede compartir, sino de si se aceptan las descargas. Donde las descargas no se aceptan (iPhone, iPad y similares), no se muestra el botón «Guardar», no se abre la pantalla de compartir y solo se guía el guardado con pulsación larga, en palabras cortas que caben en una línea: «Mantén pulsada la foto para guardar» y «Mantén pulsado el vídeo para guardar». Los otros ocho idiomas mantienen la misma brevedad en una línea. La imagen y el vídeo de la pantalla de resultado no llevan ningún ajuste que detenga la llamada por pulsación larga ni la selección; ambos quedan por defecto. La guía existe en los nueve idiomas. No es la forma completa formal; es una medida temporal hasta que se encuentre una manera de guardar con una pulsación del botón de guardar. Según lo comprobado el 2026-12-21, una página web no puede guardar directamente en Fotos en el iPhone; los intentos de descarga (una dirección escrita en la página, un Blob con el tipo oculto y una dirección real del lado del servidor) fallaron todos en un iPhone real, y la pantalla de compartir da un rodeo por la pantalla de destino de compartir de la aplicación Muse, así que el autor eligió solo la pulsación larga. El 2026-12-21, en el lugar de preguntas de Discord, Milton respondió también que un Space por sí solo no puede guardar directamente en Fotos con una pulsación del botón de guardar, que el permiso para escribir en Fotos pertenece solo a la aplicación y una página web no tiene dónde pedirlo, y que la guía actual de pulsación larga es la mejor medida temporal que puede ofrecer quien hace un Space. Una forma que termina sin poder guardar no es la forma completa.
- Cuando la cámara no se puede usar, no se concede el permiso o no se encuentra cámara, cada caso recibe su propia línea comprensible con guía hacia «Elegir una foto».
- Aunque la comprobación del armario vinculado termine mientras se usa la cámara, la pantalla no vuelve a la pantalla inicial y el permiso de la cámara se pide una sola vez. Las actualizaciones de estado cambian en el sitio solo las opciones de atuendos y la guía de una línea; la pantalla no se reconstruye. Aunque la pantalla se recargue, muestra la pantalla de captura desde la primera visualización, y la cámara solo empieza cuando se pulsa «Reanudar la cámara».

## Vincular un armario

Vincular es la cámara mirando al arrancar. No es ni un envío desde el lado del armario ni una patrulla.

- La primera vez busca espacios que tengan trajes. Si los encuentra, ofrece «¿Qué armario vinculamos?» con nombres y cantidades de trajes. Si no, pregunta si crear un armario. «Decidirlo luego» también se ofrece, y la vinculación se puede decidir o cambiar en cualquier momento en Ajustes.
- Cuando un armario se crea por primera vez, los trajes aumentan de la misma manera. Cada vez que el propietario pide en el chat «Haz un traje nuevo y ponlo en el armario», se añade un traje, y se une a las opciones la próxima vez que se abre la cámara. Las imágenes de los trajes están hechas con el fondo transparente. Como el fondo es transparente, la figura se puede recortar limpiamente siguiendo su contorno y terminarse como expositor de acrílico.
- Cada vez que abres la cámara, comprueba en el armario vinculado si hay trajes nuevos o rehechos. La comprobación avanza en segundo plano y la cámara sigue usable. El progreso se muestra en una línea en la parte superior de la pantalla (por ejemplo, «Haciendo la figura de acrílico del traje "Luna de café" (3 de 12)»).
- Cada traje a importar se termina con el proceso de `ACRYLIC-STAND.md` y se comprueba ampliado en los pies y el contorno antes de unirse a las opciones. Las novedades llevan una marca roja que se borra al elegirlas. Los trajes retirados del armario también salen de las opciones. Los trajes sin cambios no se rehacen.
- Los seis incluidos (de siempre, café, jardín, uniforme escolar, ovejita, panda) funcionan desde el principio. Una vez vinculado, los trajes del armario se convierten en las opciones.
- La comprobación ocurre solo al abrir la cámara, cuando se elige el armario vinculado, y cuando se pulsa «Comprobar trajes nuevos ahora» en Ajustes. No hay patrulla temporizada.

## Lenguas

Nueve lenguas de interfaz: japonés, inglés, francés, chino simplificado, chino tradicional, coreano, español, italiano y alemán.

- La primera vez empieza en la lengua del dispositivo y la guarda. Después, solo la lengua guardada es la lengua de la interfaz; la lengua del dispositivo no se vuelve a leer. Se puede cambiar en cualquier momento en Ajustes y se mantiene tras salir y volver.
- Cada texto de pantalla pasa por el catálogo de lenguas. Las frases no se ensamblan desde fragmentos; los números y nombres entran por marcadores dentro de la frase. Cada texto existe en las nueve lenguas.
- El nombre del armario vinculado y los nombres de los trajes importados son datos, mostrados sin traducir tal cual. Solo los nombres de los seis trajes incluidos siguen la lengua de la interfaz.
- Las líneas que Muse escribe para la pantalla, como el progreso y los resultados, se escriben en la lengua de la persona.

## El nombre en pantalla

El nombre en pantalla es el nombre del Muse del propietario. Una forma en la que el nombre del Muse del autor quedara fijo en pantalla no es la forma terminada.

- El nombre se guarda en los ajustes en dos formas: la forma de trato del propietario y la forma con el sufijo afectuoso usado en japonés. El Muse despertado al arrancar informa primero de su propio nombre mediante la operación reportMuseName. Un Muse que no ha recibido nombre informa Muse en ambas formas.
- Cada texto de petición —buscar un armario para vincular, comprobar trajes, crear un armario y actualizar— comienza con una frase que ordena informar del nombre. El nombre de ejemplo en esos textos es ficticio (Luna), no un ejemplo para copiar del nombre del autor.
- Cuando un arranque no despierta nada y el nombre aún no se ha obtenido, se ejecuta una vez un arranque que solo pregunta el nombre. Los reintentos distan al menos treinta minutos. Mientras se espera el nombre, la pantalla vuelve a leer periódicamente, y la presentación cambia cuando el nombre llega.
- Hasta que el nombre llega, la pantalla muestra Muse.
- Las frases de la pantalla llevan el nombre mediante un marcador en las nueve lenguas: la tarjeta de inicio, el botón de volver a la posición y su mensaje de finalización, el título de elección de trajes, las indicaciones de la cámara, las indicaciones de colocación de foto y de grabación, el texto alternativo, los nombres de los seis trajes integrados y el mensaje mostrado cuando no se pudo despertar al Muse. En español y en las demás lenguas, las frases no suponen el género del nombre.
- Los seis trajes integrados se hacen a partir de la figura del destinatario, y sus nombres también llevan el marcador. El nombre visible en las pantallas de referencia es un ejemplo de la pantalla del autor, no algo para copiar tal cual.
- Un nombre contenido en el nombre de un traje importado es un dato y no se reescribe. El ajuste del nombre se conserva en las actualizaciones automáticas.

## Versión y actualizaciones

- La versión son tres números (por ejemplo 1.0.0) y se muestra en Ajustes junto a la lengua. La versión actual se publica en el `version.json` del lugar de distribución.
- Cada vez que abres la cámara, lee el `version.json` del lugar de distribución (https://github.com/moonstone-jp/with-muse-camera). Solo se lee el número de versión, y solo se cree una forma simple de tres números. Si la comprobación falla, la cámara sigue funcionando y vuelve a comprobar en la próxima apertura.
- Cuando se encuentra una versión nueva por primera vez, la pantalla pide una sola vez permiso de actualización automática. Permitirlo instala esa versión, y cada versión posterior se instala automáticamente sin preguntar. Negarlo salta esa versión, y la siguiente se preguntará de nuevo. En ambos casos se puede cambiar luego en Ajustes.
- Mientras se aplica una actualización, la pantalla muestra que está actualizando, con el número de versión y el progreso. La cámara sigue usable. Al terminar, una línea de resultado queda en Ajustes. Si falla, esa versión sigue disponible y la próxima apertura puede reintentarlo.
- Actualizar lee el documento de actualización de la versión (`../../docs/updates/`), la forma completa actual de lo que cambió, y se ajusta a él conservando los datos de la persona (armario vinculado, trajes importados, lengua, permiso de actualización automática), incluido que la pantalla de versión pase a ser la nueva versión.

## Forma de la distribución

- La entrada es `SKILL.md`, una guía para personas. El contenido es esta especificación, cómo se hace la figura de acrílico con muestras reales, pantallas de referencia, documentos de actualización por versión, las demás lenguas, `version.json`, `CHANGELOG.md` y `LICENSE`.
- Los documentos se escriben como especificaciones, no como órdenes en segunda persona para la Muse que los lee. Las condiciones del mecanismo se escriben abiertamente, nunca ocultas.
- La figura de muestra es la Muse estándar y no se instala tal cual como figura de la persona destinataria; su propia figura se termina con el mismo proceso. Ningún registro personal ni material de trajes está en la distribución.
- Publicar una versión nueva eleva la versión en `version.json`, la registra en `CHANGELOG.md` y coloca el documento de actualización de esa versión (la forma completa actual de lo que cambió) en `docs/updates/`.
