---
taskInputHash: b89caf828bb2c4d9
title: Funciones Clave del Navegador
description: >-
  Una referencia completa de la compatibilidad del navegador para
  características HTML y CSS relacionadas con imágenes
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: es
---
## Funciones Principales de Imágenes Responsivas

| Característica | Soporte | Descripción |
|---------|---------|-------------|
| [`<picture>` element](https://caniuse.com/picture) | 97.29% | Contenedor para múltiples fuentes de imágenes con consultas de medios |
| Atributos `srcset` y `sizes` en `<img>`](https://caniuse.com/srcset) | 97.29% | Imágenes responsivas con descriptores de ancho/densidad |
| [CSS Image `image-set()`](https://caniuse.com/css-image-set) | 90.22%-97.09% | Imágenes de fondo responsivas en CSS |
| [Formato WebP](https://caniuse.com/webp) | 96.82% | Formato de imagen moderno con excelente compresión |
| [Formato AVIF](https://caniuse.com/avif) | 94.59% | Formato de imagen de última generación con superior compresión |
| [Formato JPEG XL](https://caniuse.com/jpegxl) | 14.07% | Formato increíblemente capaz, alcanzaría el 96% si Google lo añadiera a Chrome |
| [SVG Básico](https://caniuse.com/svg) | 97.78% | Soporte de gráficos vectoriales |

## Carga y Rendimiento

| Característica | Soporte | Descripción |
|---------|---------|-------------|
| [`loading="lazy"`](https://caniuse.com/loading-lazy-attr) | 96.01% | Carga diferida de imágenes de forma nativa |
| [`fetchpriority`](https://caniuse.com/mdn-html_elements_img_fetchpriority) | 91.15% | Controlar la prioridad de carga de recursos |
| [`decoding="async"`](https://caniuse.com/mdn-html_elements_img_decoding) | 95.56% | Decodificación asíncrona de imágenes |
| [`content-visibility: auto`](https://caniuse.com/css-content-visibility) | 89.42% | Omitir el renderizado de imágenes fuera de pantalla |

## Funciones CSS para Imágenes

| Característica | Soporte | Descripción |
|---------|---------|-------------|
| [`object-fit`](https://caniuse.com/object-fit) | 97.29% | Controlar cómo las imágenes llenan su contenedor |
| [`object-position`](https://caniuse.com/object-position) | 97.29% | Controlar la posición de la imagen dentro del contenedor |
| [`aspect-ratio`](https://caniuse.com/mdn-css_properties_aspect-ratio) | 94.78% | Establecer la relación de aspecto para contenedores de imágenes |
| [`image-orientation`](https://caniuse.com/css-image-orientation) | 96.58% | Respetar la orientación EXIF |
| [`image-orientation: from-image`](https://caniuse.com/mdn-css_properties_image-orientation_from-image) | 95.35% | Orientación automática EXIF |

## Funciones CSS para Imágenes de Fondo

| Característica | Soporte | Descripción |
|---------|---------|-------------|
| [`background-size:`](https://caniuse.com/css-background-size) | 96.68% | Ajustar el tamaño de la(s) imagen(es) de fondo en relación con el origen del fondo |
| [`background-origin`](https://caniuse.com/mdn-css_properties_background-origin) | 96.68% | Establece a qué son relativos el tamaño, el recorte, etc. del fondo |
| [`background images`](https://caniuse.com/mdn-css_properties_background-image_multiple_backgrounds) | 96.68% | Imágenes de fondo múltiples |
| [`background-blend-mode`](https://caniuse.com/css-backgroundblendmode) | 97.14% | Mezclar múltiples fondos |

## Renderizado de Imágenes

| Característica | Soporte | Descripción |
|---------|---------|-------------|
| [`image-rendering: auto`](https://caniuse.com/css-image-rendering) | 96.15% | Controlar la calidad de escalado de la imagen |
| [`image-rendering: pixelated`](https://caniuse.com/mdn-css_properties_image-rendering_pixelated) | 96% | Sugerir un renderizado pixelado |
| [`image-rendering: crisp-edges`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 19.98%	+ 76.17% = 96.15% | Sugerir un renderizado más nítido |
| [`image-rendering: -webkit-optimize-contrast`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 76.17% + 19.98% = 96.15% | (alias) Sugerir un renderizado más nítido |
| [`image-rendering: smooth`](https://caniuse.com/mdn-css_properties_image-rendering_smooth) | 2.36% | |

## Modos de Mezcla y Composición

| Característica | Soporte | Descripción |
|---------|---------|-------------|
| [`mix-blend-mode`](https://caniuse.com/css-mix-blend-mode) | 79.58-97.1% | Mezclar con elementos debajo |
| [`background-blend-mode`](https://caniuse.com/css-background-blend-mode) | 97.14% | Mezclar múltiples fondos |
| [`isolation`](https://caniuse.com/css-isolation) | 96.11% | Controlar el contexto de mezcla |

## Bordes y Efectos de Imágenes

| Característica | Soporte | Descripción |
|---------|---------|-------------|
| [`border-radius`](https://caniuse.com/border-radius) | 97.74% | Esquinas redondeadas en imágenes |
| [`box-shadow`](https://caniuse.com/css-boxshadow) | 97.74% | Sombras y efectos de resplandor |
| [`backdrop-filter`](https://caniuse.com/css-backdrop-filter) | 90.07-96.72% | Desenfoque/efectos detrás de elementos |
| [`mask-image`](https://caniuse.com/css-masks) | 92.47-97.33% | Máscaras de forma compleja |
| [`clip-path`](https://caniuse.com/css-clip-path) | 96.69% | Recortar a forma/ruta |
| [`filter`](https://caniuse.com/css-filters) | 97.16% | Filtros visuales (desenfoque, brillo, contraste, sombra, escala de grises, rotación de matiz, invertir, opacidad, sepia y saturar) |
| [`will-change`](https://caniuse.com/will-change) | 97.17% | Rara vez usado, principalmente útil para la optimización de animaciones |

## Características de SVG

| Característica | Soporte | Descripción |
|---------|---------|-------------|
| [SVG Básico](https://caniuse.com/svg) | 97.78% | Soporte de gráficos vectoriales |
| [Filtros SVG](https://caniuse.com/svg-filters) | 97.74% | Efectos visuales avanzados |
| [SVG en `<img>`](https://caniuse.com/svg-img) | 97.78% | Usar SVG como fuente de imagen |
| [Favicons SVG](https://caniuse.com/link-icon-svg) | 77.63% | Favicons vectoriales |
| [`<use>` element](https://caniuse.com/mdn-svg_elements_use) | 96.65% | Reutilizar elementos SVG |
| [Máscaras SVG](https://caniuse.com/svg-masks) | 96.21% | Efectos de enmascaramiento complejos |
| [SVG como fondo CSS](https://caniuse.com/svg-css) | 97.78% | Fondos vectoriales |

## Gradientes CSS

| Característica | Soporte | Descripción |
|---------|---------|-------------|
| [`linear-gradient()`](https://caniuse.com/css-gradients) | 97.67% | Transiciones de color lineales |
| [`radial-gradient()`](https://caniuse.com/css-gradients) | 97.67% | Transiciones de color radiales |
| [`conic-gradient()`](https://caniuse.com/css-conic-gradients) | 96.67% | Transiciones de color circulares |
| [`mask-image: linear-gradient()`](https://caniuse.com/css-masks) | 96.3% | Máscaras de opacidad gradiente |

Nota: Los porcentajes de soporte de navegadores provienen de caniuse.com a partir de febrero de 2025 y representan estadísticas de uso global. Las características con >95% de soporte generalmente pueden usarse sin alternativas en producción. Las características con >90% de soporte pueden necesitar alternativas dependiendo de tu audiencia. Las características con <90% de soporte deben usarse con precaución y con alternativas adecuadas.

## Véase También

- [caniuse.com](https://caniuse.com/)
- [Cada característica de caniuse.com](https://caniuse.com/ciu/index)
- [MDN Web Docs - Imágenes en HTML](https://developer.mozilla.org/es/docs/Learn/HTML/Multimedia_and_embedding/Images_in_HTML)
- [MDN Web Docs - Imágenes Responsivas](https://developer.mozilla.org/es/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
- [Google Web Fundamentals - Imágenes](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/image-optimization)
