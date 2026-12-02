+++
title = "Mejor configuración de Boosteroid: navegador, resolución 4K y 120 FPS"
description = "Qué navegador usar para Boosteroid, cómo cambiar la resolución o jugar en 4K, y los ajustes que dan la imagen más nítida y el menor input lag."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

Boosteroid funciona en tu navegador, así que el navegador y unos pocos ajustes deciden lo nítida que se ve la imagen y lo rápido que responde el juego. Esta guía muestra el mejor navegador, cómo cambiar la resolución y los ajustes que recomendamos. Para los ajustes que Boosteroid no muestra, usa [Boosteroid Optimizer Plus](/es/), un script gratuito y de código abierto.

## Mejor navegador para Boosteroid

**Usa Google Chrome o Microsoft Edge.** Los dos decodifican vídeo AV1 y HEVC en la tarjeta gráfica. Los dos también admiten WebGPU: Optimizer Plus lo usa para dibujar la imagen en un hilo aparte, así el ratón nunca bloquea el vídeo. Brave y Opera usan el mismo motor y también funcionan.

Firefox funciona, pero no tiene WebGPU, así que el script usa WebGL2. En Mac, usa también Chrome o Edge.

En cualquier navegador, deja activada la aceleración por hardware. En los ajustes de Sistema del navegador, activa **Usar aceleración gráfica cuando esté disponible**.

## Cómo cambiar la resolución en Boosteroid

Sin script, el reproductor web de Boosteroid elige la resolución según tu pantalla. Una pantalla 1080p recibe 1080p como máximo, y las pantallas ultrawide suelen tener barras negras.

Con Optimizer Plus:

1. Instala [Tampermonkey](https://www.tampermonkey.net/) y después [instala el script](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. En el panel de Boosteroid, abre el widget flotante de Optimizer Plus, elige una resolución y recarga la página. Dentro de un juego también puedes abrir el menú del juego, elegir una resolución en el panel de Optimizer Plus y pulsar **Aplicar**.
3. Un mensaje muestra la resolución que recibes de verdad. Si dice que el stream sigue en la resolución anterior, recarga la página.

La lista solo muestra resoluciones que acepta el servidor de Boosteroid: 16:9 y 16:10 hasta 4K (3840×2160), ultrawide 21:9 (2560×1080, 3440×1440) y 32:9 (3840×1080). **Auto** usa la resolución nativa de tu pantalla.

### Cómo jugar en 4K en Boosteroid

Elige **3840×2160 (4K)**. No necesitas una pantalla 4K: en una pantalla 1080p o 1440p, el navegador reduce el stream 4K y la imagen se ve más nítida que un stream 1080p. El 4K necesita una conexión rápida y estable, y una tarjeta gráfica que decodifique vídeo 4K por hardware. Si aparece el mensaje "Video decoder overloaded", elige una resolución más baja o 60 FPS.

## Mejor configuración para Boosteroid

- **120 FPS, incluso en una pantalla de 60 Hz.** Elígelo en los ajustes de stream de Boosteroid; el script lo hace disponible en cualquier pantalla. En nuestras pruebas a 35 Mbps, 120 FPS redujo el tiempo que espera cada fotograma en el búfer de recepción de 12–14 ms a 4–5 ms, y llegaba un fotograma nuevo cada 8 ms en lugar de cada 17 ms. En una pantalla de 60 Hz, el navegador salta los fotogramas que la pantalla no puede mostrar. Es normal.
- **Códec: automático.** El script elige AV1 cuando tu tarjeta gráfica lo decodifica por hardware (por ejemplo NVIDIA RTX serie 30 o posterior, o Intel Arc), y HEVC o H.264 en los demás casos. AV1 da una imagen más nítida con el mismo bitrate.
- **Bitrate: déjalo en manos de Boosteroid.** El script nunca lo fuerza. Si la imagen se llena de bloques, el límite es tu conexión.
- **Preset:** Competitivo para shooters (el menor procesamiento), Cinematográfico para juegos de historia, Confort para sesiones largas, Calidad Perfecta con una tarjeta gráfica potente. Los filtros avanzados siguen desactivados hasta que los actives.
- **Modo Rendimiento** en portátiles y tarjetas gráficas modestas: filtros más ligeros y más FPS.

## Cómo reducir el input lag

- Usa un cable Ethernet. Con Wi-Fi, usa 5 GHz y quédate cerca del router.
- Detén descargas, vídeos y otras pestañas pesadas mientras juegas.
- Optimizer Plus ya ajusta el búfer de recepción y, en los shooters, envía los movimientos del ratón en cuanto el ratón los registra.

## Resumen rápido

1. Chrome o Edge, con la aceleración por hardware activada.
2. Boosteroid Optimizer Plus instalado.
3. Resolución en Auto, o 4K para una imagen más nítida.
4. 120 FPS.
5. Códec automático, bitrate en manos de Boosteroid.
6. Un cable Ethernet.

> Boosteroid Optimizer Plus es un proyecto gratuito hecho por fans. No lo hace Boosteroid.
