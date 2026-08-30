# Portafolio personal — German Andres Tirado Ariza

Página HTML5 de presentación personal, construida siguiendo buenas
prácticas de semántica y accesibilidad. Actividad 2 del curso de
Diseño Web.

## Propósito y público

La página presenta mi perfil profesional como Ingeniero de Software
en formación: quién soy, mi experiencia, mis proyectos y mis
habilidades técnicas. Está dirigida a docentes y compañeros del curso,
así como a posibles empleadores o colaboradores que quieran conocer
mi trabajo.

## Estructura del proyecto

```
index.html         página principal
css/style.css       estilos
assets/avatar.svg   imagen con atributo alt
README.md           este archivo
```

## Ver el proyecto

Abre `index.html` en cualquier navegador. No requiere instalación ni
servidor.

Sitio publicado: *(agregar aquí el enlace de GitHub Pages una vez
publicado)*

## Cómo se aplicó la semántica HTML5

| Etiqueta | Uso en esta página |
|---|---|
| `<header>` | Identidad del sitio y navegación principal |
| `<nav>` | Enlaces a cada sección, con `aria-label` |
| `<main>` | Todo el contenido único de la página (una sola vez) |
| `<section>` | Cada bloque temático (inicio, sobre mí, proyectos, contacto), cada uno con su propio `<h2>` |
| `<article>` | Cada proyecto, porque tiene sentido como contenido independiente |
| `<aside>` | Habilidades técnicas: información relacionada pero secundaria al contenido principal |
| `<footer>` | Cierre de la página: derechos de autor y contacto |

Los encabezados siguen un orden jerárquico único (`h1` → `h2` → `h3`)
sin saltos de nivel.

## Cómo se aplicó la accesibilidad

- **Texto alternativo**: la imagen del avatar tiene un `alt` que
  describe su contenido visual real.
- **Enlace "saltar al contenido"**: primer elemento enfocable de la
  página; evita repetir el menú al navegar con teclado o lector de
  pantalla.
- **Formulario accesible**: cada `<input>`/`<textarea>` tiene un
  `<label>` asociado mediante `for`/`id`, y `aria-required="true"`
  refuerza los campos obligatorios.
- **Atributos ARIA**: `aria-label` en el enlace de LinkedIn, y
  `aria-labelledby` que conecta cada `<section>`/`<aside>` con su
  título visible.
- **Navegación por teclado**: todos los enlaces, botones y campos del
  formulario son alcanzables con `Tab`, con estilo de foco visible
  (`:focus-visible`).
- **Contraste de color**: la paleta (fondo `#0F1E24`, texto
  `#EAF3F1`, texto secundario `#AFC6C2`) se mantiene por encima del
  mínimo AA (4.5:1).
- **`prefers-reduced-motion`**: se respeta la preferencia del sistema
  para reducir animaciones.

## Validación

Código validado con el W3C Markup Validation Service.
