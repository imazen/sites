---
taskInputHash: 1720cf6c93c9ce8f
title: Migliori Pratiche per le Immagini nel 2024
description: >-
  Pratiche attuali migliori per immagini responsive, prestazioni e strategie di
  caricamento
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: it
---
**TL;DR: Utilizza `loading="lazy"`, `decoding="async"`, specifica le dimensioni per prevenire lo spostamento del layout, usa `srcset` con dimensioni multiple, e servi WebP con un fallback JPEG. Questo è il 90% di ciò che conta nel 2024.**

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
  alt="Testo alt descrittivo"
/>
```

### Migliori Pratiche Fondamentali per il 2024

1. **Prevenire lo Spostamento del Layout**
   - Specifica sempre gli attributi `width` e `height`
   - Usa `aspect-ratio` in CSS quando le dimensioni sono dinamiche
   - Considera l'uso di `object-fit: cover` per contenitori di dimensioni variabili

2. **Ottimizzare il Caricamento**
   - Usa `loading="lazy"` per immagini sotto la piega (supporto browser 94%+)
   - Aggiungi `decoding="async"` per aiutare la priorità del browser
   - Precarica le immagini critiche con `<link rel="preload">`
   - Considera LQIP (Low Quality Image Placeholders) per immagini di eroe

3. **Immagini Responsive**
   - Usa `srcset` con descrittori di larghezza per immagini responsive
   - Fornisci almeno 3-4 varianti di dimensione (es., 400w, 800w, 1200w, 1600w)
   - Usa l'attributo `sizes` per aiutare i browser a decidere correttamente
   - Considera l'elemento `picture` per esigenze di direzione artistica

4. **Formati Moderni**
   - Servi di default WebP (supporto browser 95%+ nel 2024)
   - Usa AVIF per immagini dove la qualità è critica (supporto 77%+)
   - Mantieni fallback JPEG per supporto legacy
   - Considera JXL per casi d'uso specializzati (supporto limitato)

### Esempi Pratici di Implementazione

**Immagine Responsive Base**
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
  alt="Paesaggio di ghiacciaio"
/>
```

**Elemento Picture Consapevole del Formato**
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
    alt="Descrizione"
  />
</picture>
```

### Ottimizzazione delle Prestazioni

1. **Immagini Critiche**
   ```html
   <link
     rel="preload"
     as="image"
     href="hero.webp"
     imagesrcset="hero.webp?w=400 400w, hero.webp?w=800 800w"
     imagesizes="100vw"
   />
   ```

2. **Caricamento Pigro con LQIP**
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
     opacity: 0; /* opacità iniziale */
     transition: opacity 0.3s;
   }
   .fade-in.loaded {
     opacity: 1; /* opacità finale */
   }
   ```

### Pattern Comuni e Soluzioni

1. **Contenitore a Dimensione Fissa con Immagine Variabile**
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

2. **Immagini di Galleria Responsive**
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

### Considerazioni sul Supporto Browser (2024)

- `loading="lazy"`: supporto globale 94%+
- `decoding="async"`: supporto globale 95%+
- WebP: supporto globale 95%+
- AVIF: supporto globale 77%+
- `aspect-ratio`: supporto globale 95%+
- `object-fit`: supporto globale 98%+

### Testing delle Prestazioni

1. Usa Lighthouse in strumenti DevTools di Chrome
2. Monitora Core Web Vitals in Search Console
3. Testa il Largest Contentful Paint (LCP) per immagini di eroe
4. Controlla i punteggi di Cumulative Layout Shift (CLS)
5. Verifica il comportamento del lazy loading con la scheda Performance

### Errori Comuni da Evitare

1. Non saltare gli attributi `width` e `height`
2. Non caricare in ritardo immagini sopra la piega
3. Non servire immagini sovradimensionate ai dispositivi mobili
4. Non dimenticare di comprimere e ottimizzare le immagini
5. Non ignorare il testo `alt` per l'accessibilità
6. Non fare affidamento sul ridimensionamento lato client
7. Non utilizzare JPEG per immagini con testo o bordi nitidi

### Conclusione

Concentrati sui fondamenti: prevenire lo spostamento del layout, ottimizzare il caricamento, utilizzare immagini responsive e servire formati moderni. Le basi (dimensioni corrette, caricamento pigro e srcset) ti porteranno al 90% del tragitto. Testa approfonditamente tra i dispositivi e monitora le metriche di prestazione per garantire che la tua implementazione funzioni come previsto.
