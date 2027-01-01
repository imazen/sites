---
taskInputHash: 7810f12afe689a7b
title: Beste Praktiken für Bilder im Jahr 2024
description: 'Aktuelle Best Practices für responsive Bilder, Leistung und Lade-Strategien'
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---
**TL;DR: Verwende `loading="lazy"`, `decoding="async"`, gib Abmessungen an, um Layoutverschiebungen zu verhindern, nutze `srcset` mit mehreren Größen und serviere WebP mit JPEG-Fallback. Das sind 90% der wichtigen Dinge im Jahr 2024.**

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
  alt="Beschreibender Alternativtext"
/>
```

### Wichtige Best Practices für 2024

1. **Layoutverschiebungen Verhindern**
   - Immer `width` und `height` Attribute angeben
   - Verwende `aspect-ratio` in CSS, wenn Abmessungen dynamisch sind
   - Erwäge `object-fit: cover` für Container mit variabler Größe

2. **Ladeoptimierung**
   - Verwende `loading="lazy"` für Bilder unterhalb der Falte (über 94% Browserunterstützung)
   - Füge `decoding="async"` hinzu, um die Priorisierung des Browsers zu unterstützen
   - Lade kritische Bilder mit `<link rel="preload">` vor
   - Erwäge LQIP (Low Quality Image Placeholders) für Heldenbilder

3. **Responsive Bilder**
   - Nutze `srcset` mit Breitenbeschreibungen für responsive Bilder
   - Stelle mindestens 3-4 Größenvarianten bereit (z.B. 400w, 800w, 1200w, 1600w)
   - Verwende das `sizes` Attribut, um den Browsern bei der richtigen Auswahl zu helfen
   - Erwäge das `picture` Element für Anforderungen der Art-Richtung

4. **Moderne Formate**
   - Serviere WebP standardmäßig (über 95% Browserunterstützung im Jahr 2024)
   - Nutze AVIF für qualitätsrelevante Bilder (über 77% Unterstützung)
   - Erhalte JPEG-Fallbacks für ältere Unterstützung
   - Erwäge JXL für spezialisierte Anwendungsfälle (begrenzte Unterstützung)

### Praktische Implementierungsbeispiele

**Einfaches responsives Bild**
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
  alt="Gletscherlandschaft"
/>
```

**Formatbewusstes Picture-Element**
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
    alt="Beschreibung"
  />
</picture>
```

### Leistungsoptimierung

1. **Kritische Bilder**
   ```html
   <link
     rel="preload"
     as="image"
     href="hero.webp"
     imagesrcset="hero.webp?w=400 400w, hero.webp?w=800 800w"
     imagesizes="100vw"
   />
   ```

2. **Lazy Loading mit LQIP**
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

### Häufige Muster und Lösungen

1. **Festgröße-Container mit variablem Bild**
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

2. **Responsive Galerie-Bilder**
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

### Browserunterstützung (2024)

- `loading="lazy"`: über 94% globale Unterstützung
- `decoding="async"`: über 95% globale Unterstützung
- WebP: über 95% globale Unterstützung
- AVIF: über 77% globale Unterstützung
- `aspect-ratio`: über 95% globale Unterstützung
- `object-fit`: über 98% globale Unterstützung

### Leistungstest

1. Verwende Lighthouse in den Chrome DevTools
2. Überwache die Core Web Vitals in der Search Console
3. Teste Largest Contentful Paint (LCP) für Heldenbilder
4. Überprüfe die Werte der Kumulativen Layoutverschiebung (CLS)
5. Verifiziere das Lazy Loading Verhalten mit dem Performance-Tab

### Häufige Fehler, die vermieden werden sollten

1. `width` und `height` Attribute nicht überspringen
2. Keine Lazy Loading für oberhalb der Falte befindliche Bilder
3. Keine überdimensionierten Bilder an mobile Geräte ausliefern
4. Bilder nicht komprimiert und optimiert vergessen
5. `alt`-Text für Barrierefreiheit nicht ignorieren
6. Nicht auf clientseitige Größenanpassungen verlassen
7. JPEG nicht für Bilder mit Text oder scharfen Kanten verwenden

### Fazit

Konzentriere dich auf die Grundlagen: Layoutverschiebungen verhindern, Ladeoptimierung, Verwendung von responsiven Bildern und Bereitstellung moderner Formate. Die Grundlagen (richtige Abmessungen, Lazy Loading und srcset) erreichen bereits 90% des Ziels. Teste gründlich auf verschiedenen Geräten und überwache Leistungskennzahlen, um sicherzustellen, dass deine Implementierung wie beabsichtigt funktioniert.
