SOFTWARE VALHALLA - README

================================================================================
1. DATOS DEL PROYECTO Y AUTOR
================================================================================
Proyecto: Software Valhalla
Nombre completo: [Completar con tu nombre completo]
Clan: [Completar con tu clan]
Cohorte: Cohorte 8

================================================================================
2. ENLACES
================================================================================
Repositorio en GitHub: https://github.com/jose0507-max/moo-prueba-tecnica-oficial
Sitio publicado: [Completar con la URL del sitio publicado]

================================================================================
3. CAPTURAS Y VALIDACION W3C
================================================================================
Vista escritorio (1440 px): [Agregar ruta de captura, ej. assets/img/desktop-1440.png]
Vista movil (375 px): [Agregar ruta de captura, ej. assets/img/mobile-375.png]
Validador W3C (HTML / CSS): [Agregar ruta de captura de validacion W3C]

================================================================================
4. ESTRUCTURA DEL PROYECTO
================================================================================
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/
│   └── icons/
├── README.md
└── PROMPTS.md

================================================================================
5. DECISIONES TECNICAS
================================================================================
1) Uso de etiquetas semanticas en HTML:
   Se organizo la pagina con header, nav, main, section y article (en las
   tarjetas de testimonios) para separar claramente la navegacion, cada bloque
   de contenido y las tarjetas independientes, manteniendo un codigo ordenado.

2) Uso de Flexbox en secciones de dos columnas y layout general:
   Se eligio Flexbox en .about, .hiw-container, .questions y .main-content
   porque permite alinear columnas lado a lado en escritorio y apilarlas en una
   sola columna en tablet y celular cambiando solo flex-direction: column.
   En .how-it-works se uso flex: 1 en ambas columnas para repartir el ancho en
   partes iguales (50 % y 50 %).

3) Menu de navegacion responsive sin JavaScript:
   En lugar de ocultar los enlaces detras de un boton hamburguesa con
   JavaScript, se mantuvo visible .navlist usando flex-wrap: wrap y ajustando
   el ancho de .nav-container en los breakpoints (1024 px, 768 px y 480 px).
   Asi los enlaces bajan de linea de forma natural cuando no caben en una fila.

================================================================================
6. PLUS REALIZADOS
================================================================================
- Diseño responsive en 3 breakpoints (1024 px, 768 px y 480 px) sin menú
  hamburguesa ni JavaScript.
- Sistema de tokens en :root (variables de color y radios 999px / 24px).
- Iconos SVG en linea con fondo neon de alto contraste en .how-it-works.
- Acordeon nativo de preguntas frecuentes con <details> y <summary> sin JS.
- Plus A (Framework CSS): No se utilizo un framework externo; se trabajo con
  CSS puro para tener control directo del diseño, Flexbox y breakpoints.

================================================================================
7. DECLARACION DE USO DE IA
================================================================================
Uso de IA: Si.
En que se utilizo: Apoyo para resolver alineacion con Flexbox, corregir
especificidad CSS, aplicar la paleta de variables en :root, crear iconos SVG
en linea, estructurar la seccion .questions, definir los 3 breakpoints
responsive (1024 px, 768 px y 480 px) y organizar la seccion de testimonios
sin JavaScript.
Donde esta documentado: En el archivo PROMPTS.md en la raiz del proyecto.

================================================================================
8. RETOS ENCONTRADOS Y COMO SE RESOLVIERON
================================================================================
- Desalineacion en .how-it-works y ancho incorrecto en .little-title:
  .hiw-description tenia width: 100% y .info tenia width: 80%, dejando espacio
  vacio a la derecha. Se igualaron ambas columnas con flex: 1 y .info al 100 %.
  Ademas, el selector .about-container p tenia mas especificidad que
  .little-title; se corrigio usando .about-container p:not(.little-title).

- Scroll horizontal en tablet y celular:
  La imagen fija de 400 px en .about, el ancho del input dentro de .signup-form
  y la fila de testimonios causaban desbordamiento. Se resolvio usando
  porcentajes, min-width: 0 en el input y pasando a 1 columna desde
  max-width: 768px.

- Navegacion de testimonios y preguntas frecuentes sin JavaScript:
  Para mantener la pagina como maquetacion pura sin JS, se usaron etiquetas
  nativas <details> y <summary> en preguntas frecuentes y enlaces circulares
  (#testimonial-1, #testimonial-2, #testimonial-3) con :target en testimonios.
