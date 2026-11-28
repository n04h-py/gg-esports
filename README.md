# GG Esports - PEC 4

Maquetación en HTML y CSS de la web de GG Esports, un local de gaming con reservas, torneos y comunidad. Parte del diseño de Figma de la PEC 3 (y del trabajo de investigación y wireframe de las PEC 1 y 2).

- Figma de la PEC 3: (poner enlace)
- Web publicada: https://ggsesports.netlify.app

## Páginas

- `index.html`: portada con hero, problemas del jugador, beneficios, datos de la comunidad, testimonios y preguntas frecuentes.
- `reservas.html`: opciones de reserva, tarifas de cada servicio y formulario.
- `torneos.html`: próximos torneos, ranking e inscripción.
- `comunidad.html`: top de jugadores, MVP, mejores jugadas, retos y galería.
- `contacto.html`: formulario, pasos y vías de contacto.

## Navegación

```mermaid
flowchart LR
  subgraph menu["Header y footer (en todas las páginas)"]
    I[index.html]
    R[reservas.html]
    T[torneos.html]
    C[comunidad.html]
    K[contacto.html]
  end

  I -->|Reservar ahora| R
  I -->|Ver torneos| T
  T -->|Inscribirme| T2[#inscripcion]
  C -->|Ver ranking / Mejores jugadas| C2[#ranking y #jugadas]
  C -->|Reservar ahora| R
  K -->|Enviar mensaje| K2[#formulario]
  K -->|Ir a reservas| R
  R -->|Tarjetas de opciones| R2[#ordenadores, #consolas, #salas...]
```

## Carpetas

```
index.html, reservas.html, torneos.html, comunidad.html, contacto.html
css/    variables.css, base.css, components.css, pages.css
js/     main.js
img/    logo, favicon e imagen para compartir (Open Graph)
```

Los CSS se enlazan en este orden desde cada HTML: variables, base, componentes y páginas.

## Componentes que se repiten

- **Header y footer**, iguales en todas las páginas.
- **Botón** (`btn`, `btn--outline`).
- **Hero** (`hero`, `hero--photo`).
- **Tarjeta** (`card`) y **dato destacado** (`stat`).
- **Formulario** (`form`) en reservas, torneos y contacto.
- **Tabla** (`data-table`) para tarifas y rankings.

Uso BEM para los nombres de clase (`bloque__elemento--modificador`).

## Cosas que quedan para la PEC 5

Están marcadas en el HTML con un comentario `PEC5` y el atributo `data-js`:

- Menú móvil (`nav-toggle`): ahora funciona solo con CSS.
- Preguntas frecuentes como acordeón (`faq`).
- Filtro de torneos (`tournament-filter`).
- Ordenar el ranking (`ranking`).
- Mejores jugadas en un modal (`clips`).
- Galería con lightbox (`gallery`).
- Validación de los formularios (`form`).

## Cambios respecto al diseño

- Los botones tienen el degradado más oscuro porque con el azul claro el texto blanco no se leía bien (poco contraste).
- Los textos azules sobre fondo claro también son más oscuros por lo mismo.
- Las tarjetas de reservas llevan a su sección, no todas a `#reserva`.
- El footer es más completo: navegación y datos de contacto.
- Los formularios tienen `label` en cada campo, y he añadido fecha, jugadores, radio y checkbox donde tenía sentido.
- `contactos.html` pasa a llamarse `contacto.html`.

## Recursos

- Iconos de [Font Awesome](https://fontawesome.com) (enlazado por CDN).
- Fotos de [Unsplash](https://unsplash.com), por URL.
- Logo propio de GG Esports.

## CSS

- Todos los colores están como variables en `variables.css`.
- No uso `!important`.
- Las medidas están en `rem`, `%`, `vh` y `fr`; los `px` solo en los `@media` y en los bordes de 1px.
- Selectores de una sola clase para mantener la especificidad baja.
- Cosas vistas en clase que he usado: `::before` y `::after`, `::placeholder`, `background-blend-mode`, `object-fit`, `picture` con media query, `@keyframes`, selectores de atributo, `accent-color` y `cursor`.
