# Valhalla Landing

Landing page de **Valhalla**, una startup de Medellín que audita la calidad y la seguridad del software de pymes latinoamericanas. Proyecto de la **Prueba Técnica Frontend · Coder Junior**, construido solo con HTML y CSS (sin JavaScript).

- **Nombre completo:** John Arley Restrepo Quintero
- **Clan:** Van Rossum
- **Cohorte:** 8

## Enlaces

- **Repositorio:** https://github.com/ArleyTk/valhalla-landing-arley-restrepo
- **Sitio publicado (GitHub Pages):** https://arleytk.github.io/valhalla-landing-arley-restrepo/ *(verifica que cargue antes de entregar)*

## Capturas

**Móvil (375 px)**

![Captura en móvil a 375 px](assets/img/screenshot-mobile-375.png)

**Escritorio (1440 px)**

![Captura en escritorio a 1440 px](assets/img/screenshot-desktop-1440.png)

**Validador W3C**

![Resultado del validador W3C](assets/img/screenshot-w3c.png)

## Tecnologías

- HTML5 semántico
- CSS vanilla con variables, Flexbox y Grid, enfoque mobile-first
- Fuente Inter (Google Fonts, pesos 400, 500, 600 y 700)
- Bootstrap 5.3.3 por CDN, solo la hoja de estilos y solo en la sección de Precios (Plus A)
- Git y GitHub (ramas, commits convencionales y Pull Requests) con GitHub Pages

## Estructura

```
valhalla-landing-arley-restrepo/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/
│   └── icons/
├── README.md
└── PROMPTS.md
```

## Decisiones técnicas

### 1. Etiquetas semánticas y `<details>` para las preguntas frecuentes
Usé `header`, `nav`, `main`, `section`, `article` y `footer` en lugar de `div` porque cada etiqueta le dice al navegador, a los lectores de pantalla y a los buscadores qué es ese contenido. Por ejemplo, cada testimonio es un `article` con un `blockquote` para la cita y un `figcaption` para el autor. Para las preguntas frecuentes elegí `<details>` y `<summary>`, porque se abren y cierran solos sin JavaScript y funcionan con el teclado.

### 2. Grid para las secciones de dos columnas y Flexbox para alinear piezas
Usé **Grid** en Nosotros, Servicios y la fila de preguntas y boletín, porque son dos columnas que se reparten el ancho (`1fr 1fr`) a partir de 913 px y una sola columna en móvil. Usé **Flexbox** donde solo hay que alinear en una dirección: el header, los formularios (campo y botón), cada servicio (ícono y texto) y la fila de tarjetas del carrusel.

### 3. Menú y carrusel sin JavaScript
- **Menú móvil:** un `<input type="checkbox">` oculto visualmente y un `<label>` con el ícono. Cuando el checkbox está marcado, el selector `.menu-toggle:checked ~ .main-nav` muestra el menú. El checkbox sigue recibiendo foco, así que se puede abrir con el teclado.
- **Carrusel:** un contenedor con `display: flex` y `overflow-x: auto`. Cada tarjeta tiene un `id` (`testimonial-1`, `testimonial-2`, `testimonial-3`) y los tres círculos son enlaces ancla (`href="#testimonial-1"`, etc.) que desplazan el contenedor hasta la tarjeta.

## Plus realizados

### Plus A · Sección de Precios con Bootstrap 5.3
- **Framework elegido:** Bootstrap 5.3.3, cargado solo como hoja de estilos desde su CDN, antes de `css/styles.css`.
- **Por qué Bootstrap y no Tailwind:** Tailwind por CDN necesita una etiqueta `<script>`, y el proyecto debe tener cero JavaScript. Bootstrap solo necesita la hoja de estilos, y además ya conocía varias de sus clases.
- **Cómo lo usé:** grid con `row row-cols-1 row-cols-lg-3 g-4`, cada plan como `card`, beneficios en `list-group`, y el plan Pro destacado con un `badge`. No usé su JavaScript ni sus componentes que lo necesitan.
- **Cómo lo adapté al diseño:** `data-bs-theme="dark"` en la sección y variables `--bs-*` sobrescritas solo dentro de `#pricing`, sin editar el archivo de Bootstrap.
- **Para que el resto de la página no cambie:** renombré mis clases `.container` y `.btn-primary` a `.page-container` y `.cta-button` para que no choquen con las de Bootstrap, y añadí unas líneas que contrarrestan su reset global.

### Plus B · Uso de IA
Documentado en [PROMPTS.md](PROMPTS.md).

## Declaración de uso de IA

**Sí, usé IA.** Usé Claude (Anthropic) para:

- planear la prueba y detectar contradicciones en el enunciado;
- generar un primer borrador del HTML y el CSS, que luego revisé, traduje al inglés y modifiqué;
- resolver errores de Git y entender técnicas como los enlaces ancla del carrusel;
- generar la sección de Precios con Bootstrap, y apoyarme para redactar este README y el PROMPTS.md a partir de mi trabajo.

Los prompts (con su redacción refinada), lo que respondió la IA y lo que conservé o cambié están documentados en [PROMPTS.md](PROMPTS.md).

## Retos encontrados y cómo los resolví

- **Primer commit y conexión con GitHub.** El primer `git commit` falló porque Git no tenía mi nombre configurado, y el remoto quedó guardado con una URL de ejemplo (`tuusuario`). Configuré `user.name` y `user.email`, corregí la URL con `git remote set-url` y recreé las ramas `main`, `develop` y `feat/...` ya con un commit inicial.
- **Menú y carrusel sin JavaScript.** Los resolví con un checkbox y `:checked`, y con `overflow-x` más enlaces ancla, como explico en las decisiones técnicas. Quité reglas que no funcionaban (como `:target` sobre los círculos) y las que la prueba no pedía.
- **Instrucciones contradictorias en el enunciado.** El documento pedía a la vez cero JavaScript y un `js/main.js`, CSS vanilla y Foundation, y sin npm y con npm. Seguí las reglas generales de la prueba y evité todo lo que las contradecía.
- **Bootstrap afectando al resto de la página.** Al cargarlo, su reset global cambió algunos estilos. Lo resolví renombrando mis clases que chocaban y añadiendo unas líneas de CSS que devuelven esos valores a como estaban.
