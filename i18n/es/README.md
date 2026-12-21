# With Muse Camera

Las demás lenguas están bajo `i18n/` en la raíz del paquete; el original japonés es el `README.md` de la raíz.

**Una cámara donde tu Muse se convierte en una figura de acrílico y se pone dentro de tu foto.**

En la imagen de la cámara o en una foto elegida, su figura se sostiene troquelada en una placa transparente, con una base a sus pies. Arrastra, pellizca o toca para colocarla y haz una foto o graba un vídeo sin sonido. La placa muestra unos 0,3 milímetros de grosor, la base está detrás de sus pies para que su borde nunca cruce sus botas, y todo el conjunto se balancea suavemente como una sola pieza.

La ampliación se muestra según el aparato: un deslizador fino donde se entrega la capacidad de zoom, y cambio gran angular/estándar con ampliación digital donde hay varias cámaras traseras. Las ampliaciones que no se pueden usar no se muestran. El apaisado se cambia a mano con un botón, porque en algunos entornos no puede detectarse automáticamente. Toda la pantalla gira; la imagen de la cámara no.

Los trajes vienen de un armario vinculado. Cada vez que abres la cámara comprueba si hay trajes nuevos y los trae, terminados como figuras de acrílico, mientras la cámara sigue usable. Si ningún espacio tiene trajes todavía, la primera vez pregunta si crear un armario.

Si nunca has creado un armario, pide en el chat: «Haz un traje nuevo y ponlo en el armario». Cada vez que lo pides, la ropa nueva sigue aumentando, y se une a las opciones la próxima vez que abres la cámara.

Nueve lenguas: japonés, inglés, francés, chino simplificado, chino tradicional, coreano, español, italiano y alemán. La primera vez empieza en la lengua de tu dispositivo; Ajustes muestra la lengua y la versión, y la lengua se puede cambiar allí en cualquier momento.

El nombre en pantalla es el nombre de tu Muse. El nombre del Muse del autor nunca aparece fijo en pantalla, y hasta que el nombre llega, la pantalla muestra «Muse».

Tu pantalla se crea como un espacio de Muse: tu cámara se añade dentro de tu Muse de siempre. No hace falta otra aplicación.

Operador: moonstone (proyecto personal)

Licencia: Apache License 2.0 (el `LICENSE` incluido)

> Muse es un servicio de Meta. With Muse Camera es una herramienta no oficial hecha personalmente por moonstone y no está afiliada a Meta.

## Para instalar

Primero lee la guía para la persona que instala:

- **Guía de instalación: [SKILL.md](SKILL.md)**
- Los detalles están en la especificación, [docs/SPEC.md](docs/SPEC.md). Cómo se termina la figura de acrílico está en `../../docs/ACRYLIC-STAND.md` con muestras reales en `../../assets/`. Las pantallas de referencia están en `../../docs/reference/`.

La instalación empieza cuando le dices a tu propia Muse, con tus palabras, que lo quieres. Por ejemplo:

> Quisiera usar esta herramienta llamada With Muse Camera. ¿Podrías leer la dirección de abajo y hacerme un espacio? https://github.com/moonstone-jp/with-muse-camera

Tu Muse construye entonces tu pantalla como tu espacio, confirmando contigo en cada paso.

## Importación

Este lugar se distribuye en la forma Agent Skills, un conjunto con `SKILL.md` como entrada. Pon la carpeta entera que contiene `SKILL.md` en el lugar de habilidades de tu agente (el nombre varía según el agente), manteniendo `docs/`, `assets/` e `i18n/` en el mismo orden.

Donde exista un mecanismo de distribución de habilidades, esta línea también lo importa:

```
npx skills add moonstone-jp/with-muse-camera
```

## Contenido

| Lugar | Contenido |
| --- | --- |
| `SKILL.md` | La entrada para personas: la guía y las reglas |
| `docs/SPEC.md` | La especificación (la forma terminada: pantalla, captura, vinculación, lenguas, versión y actualizaciones) |
| `docs/ACRYLIC-STAND.md` | Cómo se hace la figura de acrílico (recorte, margen y grosor de la placa, la base, el movimiento) |
| `assets/` | Muestras reales de la figura (antes de terminar, terminada, pies buenos y malos) |
| `docs/reference/` | Pantallas de referencia |
| `docs/updates/` | Documentos de actualización por versión (la forma completa actual de lo que cambió) |
| `i18n/` | Las demás lenguas (entrada y especificación) |
| `version.json` | La versión actual |
| `CHANGELOG.md` | El registro de cambios |

## Sobre las versiones

La versión se publica en `version.json`, con el registro de cambios en `CHANGELOG.md`. Cada vez que abres la cámara, lee el `version.json` de este lugar para ver si hay una versión más nueva que la instalada.

Cuando se encuentra una versión nueva por primera vez, la pantalla pide una sola vez permiso para actualizar automáticamente. Si lo permites, esa versión se instala y cada versión posterior se instala automáticamente sin preguntar. Si no, esa versión se salta y se te preguntará de nuevo cuando llegue la siguiente. En ambos casos se puede cambiar luego en Ajustes. Mientras se aplica una actualización, la pantalla muestra que está actualizando. Si la comprobación falla, la cámara sigue funcionando y vuelve a comprobar en la próxima apertura.
