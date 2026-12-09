# Prompts — Software Valhalla

## 1. Alineación con Flexbox
- **Objetivo:** Centrar la sección `.how-it-works` y entender `flex: 1`.
- **Prompt exacto:** `"alinea la section con clase how-it-works al centro"` / `"por qué flex 1, qué significa eso?"`
- **Técnica aplicada:** Contexto (`style.css`) + Tarea directa.
- **Respuesta de la IA:** Igualó ambas columnas con `flex: 1`, `width: 100%` en `.info` y `gap: 40px`, y explicó que `flex: 1` reparte el espacio por igual.
- **Qué se conservó o cambió:** Se conservó `flex: 1` porque equilibró el bloque; luego se ajustó `.how-it-works` a `width: 78%`.

## 2. Colores y radios
- **Objetivo:** Aplicar la paleta oficial, tipografía `Inter` y radios `999px` / `24px`.
- **Prompt exacto:** `"necesito que actualices solo los colores del sitio: --color-bg #0D121C ... Radio píldora 999px ... Radio tarjeta 24px ..."`
- **Técnica aplicada:** Tarea + Restricción (`"solo los colores"`) + Especificación con tokens.
- **Respuesta de la IA:** Creó variables en `:root`, actualizó fondos, textos, botones, etiquetas y bordes redondeados.
- **Qué se conservó o cambió:** Se conservaron las variables y colores; luego se quitó la validación visual del correo porque es solo maquetación.


## 3. Diseño responsive (3 breakpoints)
- **Objetivo:** Adaptar el sitio a `1024px`, `768px` y `480px` sin JS ni menú hamburguesa.
- **Prompt exacto:** `"Haz el sitio responsive con 3 breakpoints usando media queries max-width: 1024px, 768px y 480px. Reglas: NO cambies mi diseño... NO uses menús colapsados... Sin scroll horizontal..."`
- **Técnica aplicada:** Tarea + Restricciones claras + Formato de salida (resumen por breakpoint).
- **Respuesta de la IA:** Agregó los 3 `@media` al final de `css/styles.css`, permitió `flex-wrap` en el menú y pasó las secciones de 2 columnas a 1 desde `768px`.
- **Qué se conservó o cambió:** Se conservaron los breakpoints; luego se apilaron las tarjetas de testimonios en columna al quitar el carrusel.

## Reflexión
La IA dio respuestas incorrectas o de más en dos momentos: primero entregó los iconos como `<img>` externos y dejó texto CSS dentro de un `<path>` SVG (detectado al revisar `index.html`), y también agregó validación CSS de correo (`:invalid`) y un carrusel con `@keyframes` que no hacían falta para una maquetación estática (detectado al probar la página y revisado hasta retirarlos).
