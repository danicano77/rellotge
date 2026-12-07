# Rellotge

Rellotge digital a pantalla completa, amb estil de despertador i fons totalment negre. És un
fitxer únic, sense dependències ni pas de compilació: funciona obrint `index.html` amb qualsevol
navegador modern i no envia res a la xarxa.

## Ús

Obre `index.html` amb doble clic (Windows) o `xdg-open index.html` (Linux). La pantalla mostra
l'hora amb dígits de set segments i la data en català.

- **Pantalla completa**: botó *Pantalla completa* o tecla **F**. Amb pantalla completa activada
  també es demana el *Wake Lock* perquè la pantalla no s'apagui (si el navegador ho permet).
- **Segons**: botó *Segons* o tecla **S**.
- **Data**: botó *Data* o tecla **D**.
- **Format 12/24 h**: botó *24 h*/*12 h* o tecla **H**.
- **Color**: selector de color per canviar el color de l'hora.
- Els controls i el cursor s'amaguen sols al cap d'uns segons; mou el ratolí o toca la pantalla
  per tornar-los a mostrar.

Les preferències (format, segons, data i color) es desen al `localStorage` del navegador.

## Detalls

- Fons `#000` i dígits LED (color configurable, vermell per defecte); els segments apagats queden insinuats.
- Els dos punts de l'hora parpellegen un cop per segon, alineats amb el rellotge del sistema.
- La mida dels dígits s'ajusta a la finestra en qualsevol orientació, amb suport per a les
  àrees segures dels mòbils.
- Respecta `prefers-reduced-motion`: amb aquesta opció els punts no parpellegen.
- En navegadors sense API de pantalla completa (per exemple Safari a l'iPhone), un avís recorda
  que es pot afegir la pàgina a la pantalla d'inici per veure-la sense barres.

## Estructura

- `index.html` — tota l'app (HTML, CSS i JavaScript).
