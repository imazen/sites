---
taskInputHash: f8957cbeba5db65a
title: Immagini di Sfondo Moderne in CSS
description: Soluzioni moderne per immagini di sfondo reattive nel 2024
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: it
---
Hai bisogno di un'immagine hero reattiva che funzioni ovunque?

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

Questa è la base. Ne hai bisogno di più? Ecco gli scenari comuni:

### Immagini Diverse per Mobile/Desktop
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

### Sovrapporre Testo sull'Immagine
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

### Sfondo a Schermo Intero
```css
.fullscreen-bg {
  background-image: url("https://i.zr.io/ri/i/santorini.jpg?w=1200");
  background-size: cover;
  background-attachment: fixed;
  min-height: 100vh;
}
```

## Funzionalità Moderne da Conoscere

### image-set() per il Cambio di Risoluzione
```css
.hero {
  /* Fallback per browser più vecchi */
  background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  /* Browser moderni */
  background-image: image-set(
    url("https://i.zr.io/ri/i/sahara.jpg?w=1200") 1x,
    url("https://i.zr.io/ri/i/sahara.jpg?w=2400") 2x
  );
}
```

### aspect-ratio per un Caricamento Stabile
```css
.hero {
  aspect-ratio: 21/9;
  background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  background-size: cover;
}
```

### Container Queries per Design Basato su Componenti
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

## Consigli per le Prestazioni

1. **Dimensionare Opportunamente**: Adatta le dimensioni dell'immagine a quelle del contenitore
   ```css
   /* Per un contenitore largo 800px */
   .hero {
     background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=800");
   }
   ```

2. **Usa WebP con Fallback**
   ```css
   .hero {
     background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200&format=webp");
   }
   ```

3. **Caricamento Pigro con Intersection Observer**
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
     background-color: #f0f0f0; /* Colore segnaposto */
   }
   ```

## Schemi Comuni

### Effetto Parallax (Senza JavaScript)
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

### Effetto Ken Burns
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

### Protezione del Testo con Sovrapposizione a Gradiente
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

## Supporto del Browser (2024)

- `image-set()`: Supporto globale del 95%+
- `aspect-ratio`: Supporto globale del 95%+
- Container queries: Supporto globale dell'89%+
- `background-size: cover`: Supporto globale del 98%+

Per una compatibilità più ampia, fornisci sempre una fallback di base con background-image prima di qualsiasi sintassi moderna.

Ricorda: le immagini di sfondo sono decorative. Se l'immagine contiene contenuti significativi, usa un tag `<img>` invece per una migliore accessibilità e SEO.
