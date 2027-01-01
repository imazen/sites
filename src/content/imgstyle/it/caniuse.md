---
taskInputHash: 0d6a0803e8a5bb6f
title: Funzionalità Chiave del Browser
description: >-
  Una guida completa sulla compatibilità dei browser per le funzionalità HTML e
  CSS relative alle immagini
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: it
---
## Funzionalità Principali delle Immagini Responsive

| Funzione | Supporto | Descrizione |
|---------|---------|-------------|
| [Elemento `<picture>`](https://caniuse.com/picture) | 97,29% | Contenitore per più sorgenti di immagini con media query |
| [Attributi `srcset` e `sizes` di `<img>`](https://caniuse.com/srcset) |  97,29% | Immagini responsive con descrittori di larghezza/densità |
| [CSS Immagine `image-set()`](https://caniuse.com/css-image-set) | 90,22%-97,09% | Immagini di sfondo responsive in CSS |
| [Formato WebP](https://caniuse.com/webp) | 96,82% | Formato di immagine moderno con ottima compressione |
| [Formato AVIF](https://caniuse.com/avif) | 94,59% | Formato di immagine di nuova generazione con compressione superiore |
| [Formato JPEG XL](https://caniuse.com/jpegxl) | 14,07% | Formato incredibilmente capace, raggiungerebbe il 96% se Google lo aggiungesse a Chrome |
| [SVG di base](https://caniuse.com/svg) | 97,78% | Supporto per grafica vettoriale |

## Caricamento e Prestazioni

| Funzione | Supporto | Descrizione |
|---------|---------|-------------|
| [`loading="lazy"`](https://caniuse.com/loading-lazy-attr) | 96,01% | Caricamento lento nativo delle immagini |
| [`fetchpriority`](https://caniuse.com/mdn-html_elements_img_fetchpriority) | 91,15% | Controlla la priorità del caricamento delle risorse |
| [`decoding="async"`](https://caniuse.com/mdn-html_elements_img_decoding) | 95,56% | Decodifica asincrona delle immagini |
| [`content-visibility: auto`](https://caniuse.com/css-content-visibility) | 89,42% | Salta il rendering delle immagini fuori schermo |


## Funzionalità delle Immagini CSS

| Funzione | Supporto | Descrizione |
|---------|---------|-------------|
| [`object-fit`](https://caniuse.com/object-fit) | 97,29% | Controlla come le immagini riempiono il loro contenitore |
| [`object-position`](https://caniuse.com/object-position) | 97,29% | Controlla la posizione dell'immagine all'interno del contenitore |
| [`aspect-ratio`](https://caniuse.com/mdn-css_properties_aspect-ratio) | 94,78% | Imposta il rapporto d'aspetto per i contenitori di immagini |
| [`image-orientation`](https://caniuse.com/css-image-orientation) | 96,58% | Rispettare l'orientamento EXIF |
| [`image-orientation: from-image`](https://caniuse.com/mdn-css_properties_image-orientation_from-image) | 95,35% | Orientamento EXIF automatico |

## Funzionalità delle Immagini di Sfondo CSS

| Funzione | Supporto | Descrizione |
|---------|---------|-------------|
| [`background-size: `](https://caniuse.com/css-background-size) | 96,68% | Regola le dimensioni delle immagini di sfondo relative all'origine dello sfondo |
| [`background-origin`](https://caniuse.com/mdn-css_properties_background-origin) | 96,68% | Imposta a cosa sono relative lo sfondo-dimensione, -clip, ecc. |
| [`background images`](https://caniuse.com/mdn-css_properties_background-image_multiple_backgrounds) | 96,68% | Molteplici immagini di sfondo |
| [`background-blend-mode`](https://caniuse.com/css-backgroundblendmode) | 97,14% | Mescola più sfondi |

## Rendering delle Immagini

| Funzione | Supporto | Descrizione |
|---------|---------|-------------|
| [`image-rendering: auto`](https://caniuse.com/css-image-rendering) | 96,15% | Controlla la qualità della scalatura delle immagini |
| [`image-rendering: pixelated`](https://caniuse.com/mdn-css_properties_image-rendering_pixelated) | 96% | Sugg. rendering pixelato |
| [`image-rendering: crisp-edges`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 19,98% + 76,17% = 96,15% | Sugg. rendering più nitido/chiarificatore |
| [`image-rendering: -webkit-optimize-contrast`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 76,17% + 19,98% = 96,15% | (alias) Sugg. rendering più nitido/chiarificatore |
| [`image-rendering: smooth`](https://caniuse.com/mdn-css_properties_image-rendering_smooth) | 2,36% | |

## Modalità di Miscelazione e Compositing

| Funzione | Supporto | Descrizione |
|---------|---------|-------------|
| [`mix-blend-mode`](https://caniuse.com/css-mix-blend-mode) | 79,58-97,1% | Mescola con gli elementi sottostanti |
| [`background-blend-mode`](https://caniuse.com/css-background-blend-mode) | 97,14% | Mescola più sfondi |
| [`isolation`](https://caniuse.com/css-isolation) | 96,11% | Controlla il contesto di miscelazione |


## Bordi ed Effetti delle Immagini

| Funzione | Supporto | Descrizione |
|---------|---------|-------------|
| [`border-radius`](https://caniuse.com/border-radius) | 97,74% | Angoli arrotondati sulle immagini |
| [`box-shadow`](https://caniuse.com/css-boxshadow) | 97,74% | Ombre esteriori e effetti luminosi |
| [`backdrop-filter`](https://caniuse.com/css-backdrop-filter) | 90,07-96,72% | Effetti sfocatura dietro gli elementi |
| [`mask-image`](https://caniuse.com/css-masks) | 92,47-97,33% | Mascheratura di forme complesse |
| [`clip-path`](https://caniuse.com/css-clip-path) | 96,69% | Ritaglio a forma/percorso |
| [`filter`](https://caniuse.com/css-filters) | 97,16% | Filtri visivi (sfocatura, luminosità, contrasto, ombra di caduta, scala di grigi, rotazione del colore, inversione, opacità, seppia e saturazione) |
| [`will-change`](https://caniuse.com/will-change) | 97,17% | Poco usata, principalmente utile per l'ottimizzazione delle animazioni |


## Immagine 

## Funzionalità SVG

| Funzione | Supporto | Descrizione |
|---------|---------|-------------|
| [SVG di base](https://caniuse.com/svg) | 97,78% | Supporto per grafica vettoriale |
| [Filtri SVG](https://caniuse.com/svg-filters) | 97,74% | Effetti visivi avanzati |
| [SVG in `<img>`](https://caniuse.com/svg-img) | 97,78% | Utilizzare SVG come sorgente delle immagini |
| [Favicons SVG](https://caniuse.com/link-icon-svg) | 77,63% | Favicons vettoriali |
| [Elemento `<use>`](https://caniuse.com/mdn-svg_elements_use) | 96,65% | Riutilizzare elementi SVG |
| [Maschere SVG](https://caniuse.com/svg-masks) | 96,21% | Effetti di mascheramento complessi |
| [SVG come sfondo CSS](https://caniuse.com/svg-css) | 97,78% | Sfondi vettoriali |

## Gradienti CSS

| Funzione | Supporto | Descrizione |
|---------|---------|-------------|
| [`linear-gradient()`](https://caniuse.com/css-gradients) | 97,67% | Transizioni di colore lineari |
| [`radial-gradient()`](https://caniuse.com/css-gradients) | 97,67% | Transizioni di colore radiali |
| [`conic-gradient()`](https://caniuse.com/css-conic-gradients) | 96,67% | Transizioni di colore circolari |
| [`mask-image: linear-gradient()`](https://caniuse.com/css-masks) | 96,3% | Maschere di opacità a gradiente |


Nota: Le percentuali di supporto del browser provengono da caniuse.com a febbraio 2025 e rappresentano statistiche globali di utilizzo. Le funzionalità con supporto >95% possono generalmente essere usate senza fallback in produzione. Le funzionalità con supporto >90% potrebbero necessitare di fallback a seconda del tuo pubblico. Le funzionalità con supporto <90% dovrebbero essere usate con cautela e adeguati fallback.

## Vedi Anche

- [caniuse.com](https://caniuse.com/)
- [Ogni funzionalità di caniuse.com](https://caniuse.com/ciu/index)
- [MDN Web Docs - Immagini in HTML](https://developer.mozilla.org/it/docs/Learn/HTML/Multimedia_and_embedding/Images_in_HTML)
- [MDN Web Docs - Immagini responsive](https://developer.mozilla.org/it/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
- [Google Web Fundamentals - Immagini](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/image-optimization)
