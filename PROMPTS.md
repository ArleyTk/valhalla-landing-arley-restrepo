# PROMPTS.md · Uso de IA (Plus B)

**Herramienta usada:** Claude (Anthropic), en el chat web.
**Para qué:** planear la prueba, generar un primer borrador de HTML y CSS, resolver dudas de Git y aprender cómo funcionan algunas técnicas (carrusel sin JS, degradado, enlaces ancla).

A continuación documento 5 prompts reales, con el texto exacto que escribí.

---

## Prompt 1 · Entender la prueba y planear

**Objetivo:** entender el enunciado completo y tener un orden de trabajo paso a paso.
a
**Prompt exacto** (con el PDF de la prueba adjunto):

```
Necesito hacer esta prueba, dime cómo hacerla paso a paso
```

**Técnica aplicada:** contexto (PDF adjunto) y tarea. No incluí rol, restricciones ni formato de salida, y por eso la respuesta fue larga y general.

**Qué respondió la IA:** marcó que el documento tenía instrucciones que se contradicen (por ejemplo, "cero JavaScript" frente a pedir `js/main.js`, CSS vanilla frente a usar Foundation, "sin npm" frente a instalar con npm, y dos colores de acento distintos). Recomendó seguir las reglas generales y confirmar las dudas con el evaluador. Después dio un plan por horas: Git y ramas, HTML semántico, CSS mobile-first, menú y carrusel sin JS, plus, GitHub Pages y README.

**Qué conservé y qué cambié, y por qué:**
- Conservé el flujo de Git (`main`, `develop`, ramas `feat/...`) y los commits convencionales, porque la prueba pide historial profesional.
- Conservé la estructura semántica propuesta y la regla de un solo breakpoint (913 px).
- No usé JavaScript, Foundation ni el JS de Bootstrap, porque contradecían las reglas principales de la prueba.
- Usé el acento `#D6F98A` de la tabla oficial de tokens y el nombre Valhalla.

---

## Prompt 2 · Primer borrador de HTML y CSS

**Objetivo:** tener una base de `index.html` y `css/styles.css` que cumpliera la estructura y el sistema de diseño de la prueba.

**Prompt exacto:**

```
pasame una pequeña base de html y de css para poder guiarme
```

**Técnica aplicada:** tarea implícita. Fue un prompt corto que dependió del contexto previo.

**Qué respondió la IA:** entregó `index.html` con etiquetas semánticas (`header`, `nav`, `main`, `section`, `article`, `blockquote`, `footer`), FAQ con `<details>`, y `styles.css` con los tokens como variables, enfoque mobile-first y un único `@media (min-width: 913px)`. El menú móvil usa un checkbox y el carrusel usa `overflow-x` con enlaces ancla.

**Qué conservé y qué cambié, y por qué:**
- Conservé la estructura, los tokens, el menú con checkbox y el breakpoint de 913 px.
- Traduje los textos al inglés para parecerme al diseño de referencia y ajusté algunos títulos (por ejemplo, "We Support Teams All Over The World" y "Engagement").

---

## Prompt 3 · Entender los enlaces ancla del carrusel

**Objetivo:** poder explicar en la defensa cómo funciona el carrusel sin JavaScript.

**Prompt exacto:**

```
como hace para que al darle al boton 3 lo dirija a la tarjeta 3?
```

**Técnica aplicada:** pregunta de comprensión sobre código que ya tenía. El contexto era el HTML y el CSS de la respuesta anterior.

**Qué respondió la IA:** explicó que cada tarjeta tiene un `id` (`testimonial-3`) y cada círculo es un enlace con `href="#testimonial-3"`. El navegador busca ese `id` y desplaza el contenedor con scroll horizontal. Además, al explicarlo, reconoció que una regla de su propio CSS (`.dot:target`) no funcionaba como había dicho.

**Qué conservé y qué cambié, y por qué:**
- Conservé los `id` y los `href` tal cual, porque ahora entiendo la relación entre ambos.
- Eliminé la regla `.dot:target`, que no hacía nada.

---

## Prompt 4 · Sección de Precios con Bootstrap (Plus A)

**Objetivo:** agregar la sección `#pricing` con Bootstrap sin cambiar el resto de la página.

**Prompt exacto** (con mi `index.html` pegado):

```
Añadele bootstrap a la seccion de pricing
```

**Técnica aplicada:** Antes había preguntado si Bootstrap era obligatorio, y esa conversación aclaró que solo se permite en la sección de Precios.

**Qué respondió la IA:** entregó el HTML con la sección de Precios usando solo la hoja de estilos de Bootstrap 5.3.3: `row row-cols-1 row-cols-lg-3 g-4`, `card`, `list-group` y `badge` "Most popular", con las variables `--bs-*` sobrescritas dentro de `#pricing`. Renombró `.container` a `.page-container` y `.btn-primary` a `.cta-button` para que mis clases no choquen con las de Bootstrap, y añadió tres líneas de CSS para que el reset de Bootstrap no cambiara el resto de la página.

**Qué conservé y qué cambié, y por qué:**
- Conservé el uso de Bootstrap solo en `#pricing` y sin su JavaScript, porque así lo pide la prueba.
- Conservé los renombres de clases, porque la prueba pide que no choquen con Bootstrap.
- Los textos de los beneficios de cada plan los redactó la IA, porque el documento no los especifica.

---

## Reflexión: ¿en qué momento la IA me dio algo incorrecto y cómo lo detecté?

El error más claro fue la regla `.dot:target` en el CSS del carrusel. La IA la escribió para que el círculo del testimonio activo se pintara de color, pero `:target` selecciona el elemento cuyo `id` aparece en la URL. Ese elemento es la tarjeta, no el círculo, así que la regla nunca se activaba. Lo detecté cuando le pregunté cómo funcionaban los enlaces ancla (Prompt 3): al explicarlo, la propia respuesta mostró que el `:target` apuntaba a la tarjeta. Revisé la regla, entendí por qué fallaba y la eliminé.

Otros dos casos donde no pude confiar a ciegas en el resultado:
- **El documento de la prueba tenía instrucciones contradictorias.** La IA las señaló en vez de obedecerlas todas, pero la decisión final de qué seguir fue mía, tomando como base las reglas generales y el sentido de la prueba.
- **Mi CSS había perdido el foco visible.** No lo noté yo, lo encontró la IA al limpiar el código, y por eso conviene revisar con el validador W3C y probando con el teclado.

**Lo que aprendí:** la IA acelera el trabajo, pero hay que leer cada línea, probarla en el navegador y poder explicarla. Usar el código sin entenderlo es el riesgo principal.
