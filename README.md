# Rellotge

Rellotge digital a pantalla completa, amb estil de despertador i fons totalment negre. Funciona
obrint `index.html` amb qualsevol navegador modern i no envia res a la xarxa. És instal·lable com
a app (PWA) i funciona sense connexió.

## Ús

Obre `index.html` amb doble clic (Windows) o `xdg-open index.html` (Linux). La pantalla mostra
l'hora amb dígits de set segments i la data en català.

- **Pantalla completa**: botó *Pantalla completa* o tecla **F**. Amb pantalla completa activada
  també es demana el *Wake Lock* perquè la pantalla no s'apagui (si el navegador ho permet).
- **Segons**: botó *Segons* o tecla **S**.
- **Data**: botó *Data* o tecla **D**.
- **Format 12/24 h**: botó *24 h*/*12 h* o tecla **H**.
- **Color**: selector de color per canviar el color de l'hora.
- **Mida**: botó *Mida* o tecla **M** per triar la mida del rellotge (del 40 % al 100 %).
- Els controls i el cursor s'amaguen sols al cap d'uns segons; mou el ratolí o toca la pantalla
  per tornar-los a mostrar.

Les preferències (format, segons, data, color i mida) es desen al `localStorage` del navegador.

## Detalls

- Fons `#000` i dígits LED (color configurable, vermell per defecte); els segments apagats queden insinuats.
- Els dos punts de l'hora parpellegen un cop per segon, alineats amb el rellotge del sistema.
- La mida dels dígits s'ajusta a la finestra en qualsevol orientació, amb suport per a les
  àrees segures dels mòbils; el control *Mida* permet reduir-la si es vol.
- Respecta `prefers-reduced-motion`: amb aquesta opció els punts no parpellegen.
- En navegadors sense API de pantalla completa (per exemple Safari a l'iPhone), un avís recorda
  que es pot afegir la pàgina a la pantalla d'inici per veure-la sense barres.

## Instal·lació

En un navegador compatible (Chrome/Edge/Android, etc.), obre l'app i usa l'opció
**Instal·la l'aplicació** / **Afegeix a la pantalla d'inici**. Un cop instal·lada, s'obre en
mode aplicació i funciona sense connexió.

## Estructura

- `index.html` — tota l'app (HTML, CSS i JavaScript).
- `manifest.webmanifest` — manifest de la PWA.
- `sw.js` — service worker per a ús sense connexió.
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — icones.
