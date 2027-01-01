---
taskInputHash: b151138ac42245d4
title: Mejores Prácticas de Imágenes para 2024
description: >-
  Prácticas recomendadas actuales para imágenes responsivas, rendimiento y
  estrategias de carga
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: es
---
**TL;DR: Usa `loading="lazy"`, `decoding="async"`, especifica dimensiones para prevenir el cambio de diseño, utiliza `srcset` con múltiples tamaños y sirve WebP con respaldo JPEG. Eso es el 90% de lo que importa en 2024.**

```html
<img
  src="image.jpg" 
  srcset="image.webp?w=400 400w,
          image.webp?w=800 800w,
          image.webp?w=1200 1200w"
  sizes="(max-width: 768px) 100vw, 800px"
  loading="lazy"
  decoding="async"
  width="800"
  height="600"
  alt="Texto alternativo descriptivo"
/>
```

### Principales Mejores Prácticas para 2024

1. **Prevenir el Cambio de Diseño**
   - Siempre especifica los atributos `width` y `height`
   - Usa `aspect-ratio` en CSS cuando las dimensiones son dinámicas
   - Considera usar `object-fit: cover` para contenedores de tamaño variable

2. **Optimizar la Carga**
   - Usa `loading="lazy"` para imágenes bajo la primera pantalla (soporte del 94%+ de navegadores)
   - Agrega `decoding="async"` para ayudar en la priorización del navegador
   - Pre-carga imágenes críticas con `<link rel="preload">`
   - Considera LQIP (Marcadores de Posición de Imágenes de Baja Calidad) para imágenes hero

3. **Imágenes Responsivas**
   - Usa `srcset` con descriptores de ancho para imágenes responsivas
   - Proporciona al menos 3-4 variantes de tamaño (ej., 400w, 800w, 1200w, 1600w)
   - Usa el atributo `sizes` para ayudar a los navegadores a elegir correctamente
   - Considera el elemento `picture` para necesidades de dirección artística

4. **Formatos Modernos**
   - Sirve WebP por defecto (soporte del 95%+ de navegadores en 2024)
   - Usa AVIF para imágenes donde la calidad es crítica (soporte del 77%+)
   - Mantén respaldos JPEG para soporte legacy
   - Considera JXL para casos de uso especializado (soporte limitado)

### Ejemplos de Implementación Práctica

**Imagen Básica Responsiva**
```html
<img
  src="https://i.zr.io/ri/i/glacier.jpg?w=800"
  srcset="https://i.zr.io/ri/i/glacier.jpg?w=400 400w,
          https://i.zr.io/ri/i/glacier.jpg?w=800 800w,
          https://i.zr.io/ri/i/glacier.jpg?w=1200 1200w"
  sizes="(max-width: 768px) 100vw, 800px"
  loading="lazy"
  decoding="async"
  width="800"
  height="1200"
  alt="Paisaje de glaciar"
/>
```

**Elemento Picture Compatible con Formatos**
```html
<picture>
  <source
    type="image/avif"
    srcset="image.avif?w=400 400w,
            image.avif?w=800 800w,
            image.avif?w=1200 1200w"
    sizes="(max-width: 768px) 100vw, 800px"
  />
  <source
    type="image/webp"
    srcset="image.webp?w=400 400w,
            image.webp?w=800 800w,
            image.webp?w=1200 1200w"
    sizes="(max-width: 768px) 100vw, 800px"
  />
  <img
    src="image.jpg?w=800"
    width="800"
    height="600"
    loading="lazy"
    decoding="async"
    alt="Descripción"
  />
</picture>
```

### Optimización del Rendimiento

1. **Imágenes Críticas**
   ```html
   <link
     rel="preload"
     as="image"
     href="hero.webp"
     imagesrcset="hero.webp?w=400 400w, hero.webp?w=800 800w"
     imagesizes="100vw"
   />
   ```

2. **Carga Diferida con LQIP**
   ```html
   <div class="image-wrapper" style="background-image: url('tiny-blur.jpg');">
     <img
       src="full-image.jpg?w=1200"
       loading="lazy"
       class="fade-in"
       onload="this.classList.add('loaded')"
     />
   </div>
   ```

   ```css
   .image-wrapper {
     background-size: cover;
     background-position: center;
   }
   .fade-in {
     opacity: 0;
     transition: opacity 0.3s;
   }
   .fade-in.loaded {
     opacity: 1;
   }
   ```

### Patrones Comunes y Soluciones

1. **Contenedor de Tamaño Fijo con Imagen Variable**
   ```css
   .image-container {
     aspect-ratio: 16/9;
     width: 100%;
   }
   
   .image-container img {
     width: 100%;
     height: 100%;
     object-fit: cover;
   }
   ```

2. **Imágenes de Galería Responsiva**
   ```css
   .gallery {
     display: grid;
     grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
     gap: 1rem;
   }
   
   .gallery img {
     width: 100%;
     height: 100%;
     object-fit: cover;
     aspect-ratio: 1;
   }
   ```

### Consideraciones de Soporte de Navegadores (2024)

- `loading="lazy"`: Soporte global del 94%+
- `decoding="async"`: Soporte global del 95%+
- WebP: Soporte global del 95%+
- AVIF: Soporte global del 77%+
- `aspect-ratio`: Soporte global del 95%+
- `object-fit`: Soporte global del 98%+

### Pruebas de Rendimiento

1. Usa Lighthouse en Chrome DevTools
2. Monitorea Core Web Vitals en Search Console
3. Prueba el Largest Contentful Paint (LCP) para imágenes hero
4. Verifica las puntuaciones de Cumulative Layout Shift (CLS)
5. Verifica el comportamiento de carga diferida con la pestaña de Rendimiento

### Errores Comunes a Evitar

1. No omitas los atributos `width` y `height`
2. No uses carga diferida para imágenes en la primera pantalla
3. No sirvas imágenes de gran tamaño a dispositivos móviles
4. No olvides comprimir y optimizar imágenes
5. No ignores el texto `alt` para accesibilidad
6. No confíes en el redimensionamiento del lado del cliente
7. No uses JPEG para imágenes con texto o bordes nítidos

### Conclusión

Concéntrate en lo fundamental: prevén el cambio de diseño, optimiza la carga, usa imágenes responsivas y sirve formatos modernos. Lo básico (dimensiones adecuadas, carga diferida y srcset) te llevará al 90% del camino. Prueba exhaustivamente en diferentes dispositivos y monitorea métricas de rendimiento para asegurar que tu implementación funcione como se espera.
