# MurciaGram

Galería responsive sobre el patrimonio, la naturaleza y la gastronomía de seis municipios de la Región de Murcia. Está hecha con HTML semántico y CSS mobile-first. Los controles de «Me gusta» y la clase `.is-liked` quedan preparados para la futura fase de JavaScript.

## Diseño

- **Móvil:** menos de 600 px, una columna con Flexbox.
- **Tableta:** de 600 a 800 px, dos columnas con Grid.
- **Escritorio:** más de 800 px, Grid para la página y galería Flexbox.
- **Impresión:** fondo blanco, texto oscuro y controles ocultos.

## Imágenes

Las imágenes para móvil (400 px) y escritorio (1000 px) están en `assets/img/` y se cargan mediante `<picture>`. Para añadir fotos, coloca los originales JPG, JPEG o PNG en `assets/raw/` y ejecuta en VS Code **Terminal → Run Build Task → Optimizar imágenes MurciaGram**. La tarea requiere ImageMagick instalado y disponible como `magick`.

## Publicación

El proyecto es estático y puede desplegarse desde la raíz en GitHub Pages.
