# 🕹️ Arcade Lab (`arcade-html`)

Colección de prototipos, experimentos y minijuegos desarrollados en archivos HTML autocontenidos, jugables directamente desde el navegador sin instalaciones ni compilación previa.

👉 **Jugar ahora en GitHub Pages:** **https://sergiopa11.github.io/arcade-html/**

---

## ✨ Características

- **100 % navegador:** cada minijuego vive en un único archivo `.html` listo para abrir en local o en GitHub Pages.
- **Catálogo interactivo ([index.html](./index.html)):** buscador en tiempo real, filtros por categoría (*Favoritos*, *3D / FPS*, *Arcade*, *Puzles*, *Gestión*, *Multijugador*), récords guardados en vivo en cada tarjeta, historial de jugados recientemente y botón **Sorpréndeme**.
- **Instalable como App (PWA) con aviso de actualizaciones:** incluye [`manifest.json`](./manifest.json), [`version.json`](./version.json), iconos propios y Service Worker ([`sw.js`](./sw.js)). Cuando se sube una nueva versión a `master`, tanto la web como la app instalada muestran un aviso con las novedades y un botón para actualizar al instante.
- **Detección de dispositivo móvil:** en teléfonos y tablets, los juegos exclusivos de teclado y ratón quedan marcados y bloqueados automáticamente para evitar malas experiencias táctiles.
- **Multijugador y ranking online globales:** *Suika Game* y *MW: Shipment* funcionan online desde distintas casas mediante códigos o enlaces (`?sala=XXXX`), y *Algodón* incluye Ranking Global Online de Speedrun en tiempo real.

---

## 🎮 Catálogo de juegos

### 📱 Jugables en Móvil y PC
Adaptados a controles táctiles y pantallas pequeñas, además de teclado/ratón en ordenador:

| Juego | Archivo | Categorías | Descripción |
| :--- | :--- | :--- | :--- |
| 🌾 **Algodón: De esclavo a magnate** | [`algodon.html`](./algodon.html) | Gestión | Incremental y gestión económica del siglo XIX con mercado dinámico, 4 eras tecnológicas, sistema de legado y ranking de speedrun. |
| 🍉 **Suika Game: Edición Completa** | [`suika.html`](./suika.html) | Arcade, Puzles, Multijugador | Física de fusión de frutas con modo solitario, duelo contra IA, pantalla dividida local y **salas online 1 vs 1** por código o enlace. |
| 🧠 **Mente Ágil** | [`mente-agil.html`](./mente-agil.html) | Puzles | Colección de lógica y cálculo mental: Sudoku 9x9, 2048 con gestos táctiles, Cálculo Relámpago y Objetivo Numérico. |
| 🐍 **Snake: Edición Clásica HD** | [`snake.html`](./snake.html) | Arcade | El clásico arcade a 60 FPS con movimiento interpolado, aspectos desbloqueables, modo sin paredes, gestos swipe y D-Pad táctil. |

### 🖥️ Exclusivos de Navegador para PC
Requieren teclado y ratón (WASD, apuntado con ratón o *Pointer Lock*) y no disponen de adaptación táctil:

| Juego | Archivo | Categorías | Descripción |
| :--- | :--- | :--- | :--- |
| 🤪 **GACHA CHAOS 3D** | [`gacha3d.html`](./gacha3d.html) | 3D / FPS, Arcade | FPS 3D frenético en arena con doble salto, dash y 15 armas absurdas desbloqueables por gachapón. |
| 🏰 **Bastión Nocturno 3D** | [`bastion.html`](./bastion.html) | 3D / FPS | Supervivencia y construcción táctica de defensas de día para resistir oleadas nocturnas de Luna Carmesí. |
| 🎯 **MW: Shipment Tactical FPS** | [`shipment.html`](./shipment.html) | 3D / FPS, Multijugador | Combate táctico 3D en mapa cerrado con **salas online de hasta 4 jugadores**, relleno automático con bots IA y campo de tiro. |
| 🔫 **GachaGun Arena** | [`gachagun.html`](./gachagun.html) | Arcade | Shooter cenital 2D por oleadas con 15 armas, progresión de personaje de 20 niveles y habilidades en `Q`/`E`. |

---

## 🌐 Cómo jugar multijugador online con amigos

Tanto **Suika Game** (1 vs 1) como **MW: Shipment** (hasta 4 jugadores + relleno con IA) utilizan mensajería en tiempo real sobre WebSockets seguros (MQTT WSS), sin necesidad de cuenta ni servidor propio:

1. Entra en [Suika Game](https://sergiopa11.github.io/arcade-html/suika.html) o [MW: Shipment](https://sergiopa11.github.io/arcade-html/shipment.html).
2. Crea una sala o elige un **código de 4 caracteres**.
3. Pulsa **Copiar Enlace** (o comparte el código) con tus amigos. Al abrir el enlace (`?sala=XXXX`), el código queda pre-rellenado para unirse al instante desde su casa.

---

## ➕ Cómo añadir un nuevo minijuego

1. Sube el archivo `.html` a la raíz del repositorio.
2. Abre [`index.html`](./index.html) y añade una nueva entrada al array `JUEGOS` indicando `titulo`, `archivo`, `icono`, `color`, `categorias`, `movil` (`true` o `false`) y `descripcion`.
3. Haz commit y push a la rama `master` para que se publique automáticamente en GitHub Pages.
