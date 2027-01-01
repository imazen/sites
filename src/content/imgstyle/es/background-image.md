---
taskInputHash: 189228f00b52495a
title: CSS de Imágenes de Fondo Modernas
description: Soluciones modernas para imágenes de fondo receptivas en 2024
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: es
---
¿Necesitas una imagen de héroe receptiva que funcione en todas partes?

```css
.hero {
  aspect-ratio: 21/9;
  background-image: image-set(
    url("https://i.zr.io/ri/i/sahara.jpg?w=1200") 1x,
    url("https://i.zr.io/ri/i/sahara.jpg?w=2400") 2x
  );
  background-position: center;
  background-size: cover;
}
```

Esa es la base. ¿Necesitas más? Aquí están tus escenarios comunes:

### Imágenes Diferentes para Móvil/Escritorio
```css
.hero {
  aspect-ratio: 1/1;
  background-image: url("https://i.zr.io/ri/i/woman.jpg?w=800&mode=crop&width=1&height=1");
}

@media (min-width: 768px) {
  .hero {
    aspect-ratio: 21/9;
    background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  }
}
```

### Superponer Texto en la Imagen
```css
.hero {
  aspect-ratio: 21/9;
  background-image: linear-gradient(
      rgba(0, 0, 0, 0.5),
      rgba(0, 0, 0, 0.5)
    ),
    url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  background-size: cover;
  color: white;
  display: grid;
  place-items: center;
}
```

### Fondo de Pantalla Completa
```css
.fullscreen-bg {
  background-image: url("https://i.zr.io/ri/i/santorini.jpg?w=1200");
  background-size: cover;
  background-attachment: fixed;
  min-height: 100vh;
}
```

## Funciones Modernas que Deberías Conocer

### image-set() para Cambio de Resolución
```css
.hero {
  /* Compatibilidad para navegadores antiguos */
  background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  /* Navegadores modernos */
  background-image: image-set(
    url("https://i.zr.io/ri/i/sahara.jpg?w=1200") 1x,
    url("https://i.zr.io/ri/i/sahara.jpg?w=2400") 2x
  );
}
```

### aspect-ratio para Carga Estable
```css
.hero {
  aspect-ratio: 21/9;
  background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  background-size: cover;
}
```

### Consultas de Contenedor para Diseño Basado en Componentes
```css
.card {
  container-type: inline-size;
}

@container (min-width: 400px) {
  .card-bg {
    background-image: url("https://i.zr.io/ri/i/pearl-tower.jpg?w=800");
  }
}
```

## Consejos de Rendimiento

1. **Dimensionar Apropiadamente**: Ajusta las dimensiones de la imagen al tamaño del contenedor
   ```css
   /* Para un contenedor de 800px de ancho */
   .hero {
     background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=800");
   }
   ```

2. **Usa WebP con Alternativa**
   ```css
   .hero {
     background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200&format=webp");
   }
   ```

3. **Carga Perezosa con Intersection Observer**
   ```javascript
   const lazyBackgrounds = document.querySelectorAll('.lazy-background');
   
   const observer = new IntersectionObserver((entries) => {
     entries.forEach(entry => {
       if (entry.isIntersecting) {
         entry.target.style.backgroundImage = entry.target.dataset.background;
         observer.unobserve(entry.target);
       }
     });
   });
   
   lazyBackgrounds.forEach(bg => observer.observe(bg));
   ```

   ```css
   .lazy-background {
     background-image: none;
     background-color: #f0f0f0; /* Color de marcador de posición */
   }
   ```

## Patrones Comunes

### Efecto Parallax (Sin JavaScript)
```css
.parallax {
  background-image: url("https://i.zr.io/ri/i/glacier.jpg?w=1200");
  background-attachment: fixed;
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
  height: 500px;
}
```

### Efecto Ken Burns
```css
.ken-burns {
  background-image: url("https://i.zr.io/ri/i/komodo-island.jpg?w=1200");
  background-size: cover;
  animation: kenburns 20s infinite;
}

@keyframes kenburns {
  0% {
    background-size: 100%;
  }
  50% {
    background-size: 120%;
  }
  100% {
    background-size: 100%;
  }
}
```

### Protección de Texto con Superposición de Gradiente
```css
.text-protection {
  background-image: linear-gradient(
      to bottom,
      transparent,
      rgba(0, 0, 0, 0.7)
    ),
    url("https://i.zr.io/ri/i/lake-town.jpg?w=1200");
  background-size: cover;
  color: white;
}
```

## Soporte de Navegadores (2024)

- `image-set()`: 95%+ soporte global
- `aspect-ratio`: 95%+ soporte global
- Consultas de contenedor: 89%+ soporte global
- `background-size: cover`: 98%+ soporte global

Para una mayor compatibilidad, siempre proporciona una imagen de fondo básica antes de cualquier sintaxis moderna.

Recuerda: las imágenes de fondo son decorativas. Si la imagen contiene contenido significativo, utiliza una etiqueta `<img>` en su lugar para una mejor accesibilidad y SEO.
