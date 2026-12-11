# Parejas

Juego de parejas: da la vuelta a las cartas, encuentra las iguales y gánale al gato, que tiene memoria de gato. Sin anuncios. Se instala como app (PWA) y funciona sin conexión.

Juega en: https://acejudo.github.io/parejas-pwa/

## Cómo se juega

Por turnos, cada jugador da la vuelta a dos cartas. Si son iguales, se las queda y vuelve a jugar; si no, se tapan otra vez y le toca al otro. Gana quien tenga más parejas al final.

Se puede jugar contra el gato (con cuatro niveles de memoria: Gatito, Gato, Gato listo y Gato sabio) o a dos jugadores en el mismo móvil, con 12, 16, 20 o 30 cartas.

## Instalar en el móvil

- **iPhone / iPad**: abre la página en Safari → Compartir → Añadir a pantalla de inicio.
- **Android**: abre la página en Chrome → ⋮ → Instalar app.

## Detalles

- La partida y el marcador se guardan en el navegador. No hay anuncios, analítica ni peticiones a terceros.
- Fuente: [Baloo 2](https://github.com/EkType/Baloo2), bajo licencia SIL Open Font License 1.1 (ver `OFL-Baloo2.txt`).

## Actualizar

Antes de cada publicación ejecuta `node herramientas/preparar-publicacion.mjs`: recalcula la Content-Security-Policy (que autoriza el script y el CSS de `index.html` por hash) y sube la versión de `CACHE` en `sw.js` para que los móviles descarguen la nueva versión. Mientras desarrollas, tras cambiar el script o el CSS basta con `node herramientas/actualizar-csp.mjs`.
