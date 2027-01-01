---
taskInputHash: 7d66530cf1a3e7d8
title: Moderne Hintergrundbild-CSS
description: Moderne Lösungen für responsive Hintergrundbilder im Jahr 2024
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---
Brauchen Sie ein responsives Hero-Image, das überall funktioniert?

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

Das ist die Grundlage. Brauchen Sie mehr? Hier sind Ihre häufigsten Szenarien:

### Unterschiedliche Bilder für Mobil/Desktop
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

### Textüberlagerung auf Bild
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

### Vollbild-Hintergrund
```css
.fullscreen-bg {
  background-image: url("https://i.zr.io/ri/i/santorini.jpg?w=1200");
  background-size: cover;
  background-attachment: fixed;
  min-height: 100vh;
}
```

## Moderne Funktionen, die Sie kennen sollten

### image-set() für Auflösungsumschaltung
```css
.hero {
  /* Fallback für ältere Browser */
  background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  /* Moderne Browser */
  background-image: image-set(
    url("https://i.zr.io/ri/i/sahara.jpg?w=1200") 1x,
    url("https://i.zr.io/ri/i/sahara.jpg?w=2400") 2x
  );
}
```

### aspect-ratio für stabiles Laden
```css
.hero {
  aspect-ratio: 21/9;
  background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  background-size: cover;
}
```

### Container Queries für komponentenbasiertes Design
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

## Leistungstipps

1. **Passende Größe**: Bildabmessungen auf Containergröße abstimmen
   ```css
   /* Für einen 800px breiten Container */
   .hero {
     background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=800");
   }
   ```

2. **Verwendung von WebP mit Fallback**
   ```css
   .hero {
     background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200&format=webp");
   }
   ```

3. **Lazy Load mit Intersection Observer**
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
     background-color: #f0f0f0; /* Platzhalterfarbe */
   }
   ```

## Häufige Muster

### Parallax-Effekt (ohne JavaScript)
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

### Ken Burns-Effekt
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

### Gradient Overlay Textschutz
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

## Browserunterstützung (2024)

- `image-set()`: 95%+ globale Unterstützung
- `aspect-ratio`: 95%+ globale Unterstützung
- Container Queries: 89%+ globale Unterstützung
- `background-size: cover`: 98%+ globale Unterstützung

Für eine breitere Kompatibilität sollten Sie immer ein grundlegendes Hintergrundbild bereitstellen, bevor Sie moderne Syntax verwenden.

Denken Sie daran: Hintergrundbilder sind dekorativ. Wenn das Bild bedeutende Inhalte enthält, verwenden Sie stattdessen ein `<img>`-Tag für bessere Barrierefreiheit und SEO.
