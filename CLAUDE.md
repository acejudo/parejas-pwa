# Parejas: contexto del proyecto

Juego de parejas (memoria) por turnos contra el gato o a dos jugadores, pensado para una niña de 6 años muy espabilada. Proyecto personal **sin anuncios, sin dependencias y sin paso de compilación**. Se publica en GitHub Pages y se instala como PWA.

## Principios (no romperlos)

- **Simple**: HTML + CSS + JS plano en un único `index.html`. Sin frameworks, sin npm, sin bundler.
- **Táctil primero**: móvil, vertical, una sola pantalla sin scroll, áreas táctiles de 44 px.
- **Funciona solo**: `index.html` funciona aunque se abra sin el resto de archivos. El resto sirve para la PWA y la fuente.
- **Sin anuncios, analítica ni peticiones a terceros.**
- Textos de la interfaz en **español**.
- **Sin deshacer**: en un juego de memoria serviría para volver a ver cartas. Por defecto: contra el Gato (normal), 16 cartas, sonido y mascota activados.
- Las barajas son al azar (`Math.random`): no hay niveles que reproducir.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Todo el juego: CSP, estilos, marcado (incluidos los 15 dibujos de las cartas como `<symbol>` SVG) y lógica. Al final del script registra el service worker. |
| `baloo2-latin.woff2`, `OFL-Baloo2.txt` | Fuente Baloo 2 alojada (títulos, marcador, botón grande) y su licencia. |
| `sw.js` | Service worker: caché para jugar sin conexión. Constante `CACHE` con la versión. |
| `manifest.webmanifest` | Manifiesto PWA. |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Iconos. Los PNG se generan desde el SVG. |
| `herramientas/actualizar-csp.mjs` | Recalcula la CSP de `index.html`. |
| `herramientas/preparar-publicacion.mjs` | Antes de publicar: LF, CSP, `FILES` y subida de `CACHE` si hace falta. |
| `.gitattributes`, `.gitignore` | LF obligatorio (hashes de la CSP) y archivos locales ignorados. |

**Antes de publicar: `node herramientas/preparar-publicacion.mjs`** (sube `CACHE` en `sw.js` solo si hace falta; no editarla a mano). Si se añade un archivo, inclúyelo en `FILES`. La instalación usa `cache: 'reload'`; no quitarlo. Al activarse borra solo las cachés con su prefijo `parejas-`: el almacén de cachés lo comparten todos los juegos de `usuario.github.io`.

## Seguridad: Content-Security-Policy por hash

- **Después de cualquier cambio en el `<script>` o el `<style>`: `node herramientas/actualizar-csp.mjs`** (y `--comprobar` antes de un commit). Si no, el juego sale en blanco.
- Solo un `<script>` y un `<style>` en línea. Nada de `onclick=`, `style="…"` ni HTML como texto: `createElement`, `textContent` y `el.style` / `style.setProperty`.
- Saltos de línea LF siempre.
- Lo que se carga de `localStorage` se valida en `check()` y se reconstruye (lo comparten todas las páginas de `usuario.github.io`).
- Todo lo que cambie `S` empieza con `if(busy)return;`.
- Live Server: su recarga automática queda bloqueada por la CSP; recargar a mano.

## Estructura de `index.html`

- **Marcado**: un `<svg class="defs">` al principio del body con `<symbol>` `paw` (dorso) e `i0`…`i14` (pez, ratón, ovillo, luna, estrella, corazón, hoja, gota, seta, huella, flor, nota musical, pelota, leche, regalo). Colores y formas bien distintos para reconocerlos sin leer. Las cartas los usan con `<use href="#iN">` creado por `createElementNS`.
- **constantes**: `SIZES` (columnas × filas en vertical), `NAMES` (texto para lectores de pantalla), `LVLS` y `MEM` (memoria del gato), `PC` (color de cada jugador).
- **reglas**: `newDeck`, `score`, `over`, `partner` y la IA del gato (`knownPair`, `pickUnknown`, `recalled`), funciones puras sobre el estado.
- **estado y guardado**: `S = {size, mode, first, turn, deck, taken, open, mem, wins, opts}`. `taken[i]` es -1 o el jugador que se llevó la carta; la puntuación se deriva de ahí. `size`/`mode` son los de la partida en curso; `opts.size`/`opts.mode` los elegidos para la siguiente. `check()` comprueba que cada dibujo aparece 0 o 2 veces y que las dos cartas de una pareja tienen el mismo dueño.
- **dibujo**: `build()` crea las cartas una vez por partida (`builtFor`); `render()` solo cambia clases (`up`, `got`) para que el giro 3D se anime. `layout()` calcula el tamaño (proporción 4:5) y, en pantallas apaisadas, **traspone** la rejilla (fila ↔ columna) con `gridRow`/`gridColumn`: cada carta conserva sus vecinas y no se pierde lo memorizado al girar la tableta.
- **jugar**: `tap()` → `flip()` → con dos cartas, `resolve()` (pareja: se la queda y repite; si no, tiemblan, se tapan y cambia el turno). `cpuTurn()` juega hasta que falla. `finish()` apunta el resultado una sola vez; `win()` solo lo muestra.
- **victoria**, **ajustes**, **mascota** (frases en `PH`), **sonido** (`sndFlip` es el propio del juego), **arranque**.

## Probar

- Local: Live Server o abrir `index.html`. El service worker solo se registra en https.
- Tamaño móvil (~390×800) y el caso más apretado: 30 cartas a 360 px de ancho (cartas de 60×75 px, sin scroll). Apaisado a 1000 px: la rejilla se traspone a 6×5.
- Partida completa en headless leyendo `deck` del `localStorage` (clave `parejas-v1`) para saber dónde están las parejas.

## Despliegue

Repositorio `parejas-pwa` en GitHub, Pages desde `main` en la raíz: `https://acejudo.github.io/parejas-pwa/`.

## Decisiones tomadas

- **Memoria del gato** (`MEM`): al ver una carta (la levante quien la levante) la recuerda con probabilidad *aprende*; al empezar su turno olvida cada recuerdo con probabilidad *olvida*. Gatito .5/.2, Gato .65/.12, Gato listo .9/.04, Gato sabio 1/0 (nunca olvida). En su turno: si recuerda una pareja entera va a por ella; si no, levanta una carta que no recuerde y, si recuerda la compañera, la levanta; si no, otra desconocida. En pruebas, el Gato sabio empató 4–4 aunque la niña simulada fallaba a propósito sus 4 primeros turnos.
- El Gatito era .35/.25 y se quedaba sin parejas demasiado a menudo (aburría). Simulación de 20 000 partidas de 16 cartas contra una niña que aprende .85 y olvida .05: con .35/.25 el gato hacía 1,2 parejas de media, 0 parejas en el 39 % y ganaba el 3 %; con .5/.2, 1,8 parejas, 0 en el 26 % y gana el 9 % (el Gato .65/.12: 2,7 parejas, gana el 21 %).
- El gato se queja ("¡Esa me la sabía yo!") si le quitas una pareja que tenía en la memoria; el Gato sabio no dice "se me olvidó".
- Si el gato hace 2 o más parejas seguidas en su turno, se burla (cara `tease`: guiño y lengua fuera) con una risita `sndGiggle` ("jijiji"), como en volteo-pwa. `sndMeow` y `sndGiggle` comparten `catVoice`.
- Se empieza por turnos: en cada partida nueva empieza el otro (`first`).
- Las cartas emparejadas quedan boca arriba con el borde del color de quien las ganó. Se atenúa el dibujo (`.fr svg`), no `.in`: una `opacity` en el elemento con `transform-style: preserve-3d` lo aplana y se vería el dorso.
- Tocar una carta en el turno del gato avisa "Espera, le toca al gato" (se comprueba antes que `busy`).
- Vibración (`vib()`, opción `opts.vib`, activada por defecto): corta al fallar (80 ms) y doble al acertar ([30,50,30]), solo en las jugadas de personas, no en las del gato. Solo Android: en iPhone/iPad no existe `navigator.vibrate` y la fila de Ajustes se oculta.
- Marcador de partidas (`wins`): se pone a cero al cambiar de modo y con "Empezar de cero".

## Ideas pendientes

- Barajas temáticas (animales, comida, números con puntos…).
- Modo solitario contra el reloj o con el menor número de intentos.
