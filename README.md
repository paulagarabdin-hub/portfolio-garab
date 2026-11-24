# Paula Garab | Portfolio de Diseño UX/UI y Producto

Portfolio personal de diseño digital, UX/UI y producto. El proyecto reúne casos de estudio, procesos de diseño y servicios profesionales.

## Sitio publicado

[Ver portfolio online](https://paulagarabdin-hub.github.io/portfolio-garab/)

## Contenido

El portfolio incluye:

- **Inicio:** presentación y selección de proyectos.
- **Sobre mí:** trayectoria, formación y herramientas de trabajo.
- **Proyectos:** galería de proyectos y casos de estudio.
- **Servicios:** disciplinas y servicios de diseño digital.
- **Contacto:** formulario de contacto.
- **Deriva:** caso de estudio de producto digital.

## Tecnologías utilizadas

- HTML5
- CSS3
- Sass / SCSS
- Bootstrap 5.3.9
- CSS Grid
- Flexbox
- Media Queries
- Git y GitHub
- GitHub Pages

## Estructura del proyecto

```text
Mi_primer_pagina/
├── assets/
├── pages/
├── scss/
│   ├── base/
│   │   ├── _base.scss
│   │   └── _tipografia.scss
│   ├── components/
│   │   ├── _buttons.scss
│   │   ├── _cards.scss
│   │   └── _components.scss
│   ├── layout/
│   │   ├── _footer.scss
│   │   ├── _header.scss
│   │   ├── _layout.scss
│   │   └── _nav.scss
│   ├── utilities/
│   │   ├── _mixins.scss
│   │   └── _variables.scss
│   └── main.scss
├── styles/
│   └── styles.css
├── index.html
└── README.md
```

## Arquitectura SCSS

Los estilos están organizados en módulos para facilitar su mantenimiento y reutilización:

- **base:** estilos generales y tipografía.
- **components:** botones, tarjetas y componentes reutilizables.
- **layout:** encabezado, navegación, pie de página y estructuras de las páginas.
- **utilities:** variables de diseño y mixins para breakpoints responsive.
- **main.scss:** archivo principal que centraliza la importación de los módulos mediante `@use`.

## Compilación de Sass

Para generar la hoja de estilos CSS utilizada por el navegador, ejecutar desde la raíz del proyecto:

```bash
sass --no-source-map ./scss/main.scss ./styles/styles.css
```

El archivo `styles.css` es el resultado compilado de los módulos SCSS.

## Despliegue

El sitio está publicado mediante GitHub Pages:

https://paulagarabdin-hub.github.io/portfolio-garab/