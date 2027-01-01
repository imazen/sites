---
taskInputHash: cf72709f6cd9c32b
title: Viktiga webbläsarfunktioner
description: >-
  En omfattande referens över webbläsarkompatibilitet för bildrelaterade HTML-
  och CSS-funktioner
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: sv
---

## Kärnfunktioner för responsiva bilder

| Funktion | Stöd | Beskrivning |
|---------|---------|-------------|
| [`<picture>` element](https://caniuse.com/picture) | 97,29% | Behållare för flera bildkällor med media queries |
| [`<img>` `srcset` och `sizes` attribut](https://caniuse.com/srcset) | 97,29% | Responsiva bilder med bredd-/täthetsbeskrivningar |
| [CSS Image `image-set()`](https://caniuse.com/css-image-set) | 90,22%-97,09% | Responsiva bakgrundsbilder i CSS |
| [WebP format](https://caniuse.com/webp) | 96,82% | Modernt bildformat med utmärkt kompression |
| [AVIF format](https://caniuse.com/avif) | 94,59% | Nästa generations bildformat med överlägsen kompression |
| [JPEG XL format](https://caniuse.com/jpegxl) | 14,07% | Otroligt kapabelt format, skulle nå 96% om Google lade till det i Chrome |
| [Grundläggande SVG](https://caniuse.com/svg) | 97,78% | Vektorgrafikstöd |

## Laddning & Prestanda

| Funktion | Stöd | Beskrivning |
|---------|---------|-------------|
| [`loading="lazy"`](https://caniuse.com/loading-lazy-attr) | 96,01% | Inbyggd bildladdning lazily |
| [`fetchpriority`](https://caniuse.com/mdn-html_elements_img_fetchpriority) | 91,15% | Kontrollera resursladdningsprioritet |
| [`decoding="async"`](https://caniuse.com/mdn-html_elements_img_decoding) | 95,56% | Asynkron bildavkodning |
| [`content-visibility: auto`](https://caniuse.com/css-content-visibility) | 89,42% | Hoppa över rendering av bilder utanför skärmen |

## CSS-bildfunktioner

| Funktion | Stöd | Beskrivning |
|---------|---------|-------------|
| [`object-fit`](https://caniuse.com/object-fit) | 97,29% | Kontrollera hur bilder fyller sin behållare |
| [`object-position`](https://caniuse.com/object-position) | 97,29% | Kontrollera bildposition inom behållare |
| [`aspect-ratio`](https://caniuse.com/mdn-css_properties_aspect-ratio) | 94,78% | Ställ in bildförhållande för bildbehållare |
| [`image-orientation`](https://caniuse.com/css-image-orientation) | 96,58% | Respektera EXIF-rotation |
| [`image-orientation: from-image`](https://caniuse.com/mdn-css_properties_image-orientation_from-image) | 95,35% | Automatisk EXIF-rotation |

## CSS Bakgrundsbildsfunktioner

| Funktion | Stöd | Beskrivning |
|---------|---------|-------------|
| [`background-size: `](https://caniuse.com/css-background-size) | 96,68% | Justera bakgrundsbild(erna)s storlek relativt till background-origin |
| [`background-origin`](https://caniuse.com/mdn-css_properties_background-origin) | 96,68% | Anger vad background-size, -clip etc. är relativt till |
| [`background images`](https://caniuse.com/mdn-css_properties_background-image_multiple_backgrounds) | 96,68% | Flera bakgrundsbilder |
| [`background-blend-mode`](https://caniuse.com/css-backgroundblendmode) | 97,14% | Blanda flera bakgrunder |

## Bildrendering

| Funktion | Stöd | Beskrivning |
|---------|---------|-------------|
| [`image-rendering: auto`](https://caniuse.com/css-image-rendering) | 96,15% | Kontrollera kvaliteten på bildskalning |
| [`image-rendering: pixelated`](https://caniuse.com/mdn-css_properties_image-rendering_pixelated) | 96% | Ge en hint om pixelering |
| [`image-rendering: crisp-edges`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 19,98%	+ 76,17% = 96,15% | Ge en hint om skarpare/fösnynigare rendering |
| [`image-rendering: -webkit-optimize-contrast`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 76,17% + 19,98% = 96,15% | (alias) Ge en hint om skarpare/fösnynigare rendering |
| [`image-rendering: smooth`](https://caniuse.com/mdn-css_properties_image-rendering_smooth) | 2,36% | |

## Blandningslägen & Komposition

| Funktion | Stöd | Beskrivning |
|---------|---------|-------------|
| [`mix-blend-mode`](https://caniuse.com/css-mix-blend-mode) | 79,58-97,1% | Blanda med element nedanför |
| [`background-blend-mode`](https://caniuse.com/css-background-blend-mode) | 97,14% | Blanda flera bakgrunder |
| [`isolation`](https://caniuse.com/css-isolation) | 96,11% | Kontrollera blandningskontext |

## Bildgränser & Effekter

| Funktion | Stöd | Beskrivning |
|---------|---------|-------------|
| [`border-radius`](https://caniuse.com/border-radius) | 97,74% | Rundade hörn på bilder |
| [`box-shadow`](https://caniuse.com/css-boxshadow) | 97,74% | Skuggränder och glödande effekter |
| [`backdrop-filter`](https://caniuse.com/css-backdrop-filter) | 90,07-96,72% | Oska/effekter bakom element |
| [`mask-image`](https://caniuse.com/css-masks) | 92,47-97,33% | Komplex formmaskering |
| [`clip-path`](https://caniuse.com/css-clip-path) | 96,69% | Beskär till form/väg |
| [`filter`](https://caniuse.com/css-filters) | 97,16% | Visuella filter (oskärpa, ljusstyrka, kontrast, skugga, gråskala, färgjustering, inverterad, opacitet, sepia och saturering) |
| [`will-change`](https://caniuse.com/will-change) | 97,17% | Sällan använd, främst användbar för optimering av animationer |

## SVG Funktioner

| Funktion | Stöd | Beskrivning |
|---------|---------|-------------|
| [Grundläggande SVG](https://caniuse.com/svg) | 97,78% | Vektorgrafikstöd |
| [SVG-filter](https://caniuse.com/svg-filters) | 97,74% | Avancerade visuella effekter |
| [SVG i `<img>`](https://caniuse.com/svg-img) | 97,78% | Använd SVG som bildkälla |
| [SVG ikoner](https://caniuse.com/link-icon-svg) | 77,63% | Vektorbaserade ikoner |
| [`<use>` element](https://caniuse.com/mdn-svg_elements_use) | 96,65% | Återanvänd SVG-element |
| [SVG-masker](https://caniuse.com/svg-masks) | 96,21% | Komplexa maskerings effekter |
| [SVG som CSS bakgrund](https://caniuse.com/svg-css) | 97,78% | Vektor bakgrunder |

## CSS-gradienter

| Funktion | Stöd | Beskrivning |
|---------|---------|-------------|
| [`linear-gradient()`](https://caniuse.com/css-gradients) | 97,67% | Linjära färgövergångar |
| [`radial-gradient()`](https://caniuse.com/css-gradients) | 97,67% | Radiella färgövergångar |
| [`conic-gradient()`](https://caniuse.com/css-conic-gradients) | 96,67% | Cirkulära färgövergångar |
| [`mask-image: linear-gradient()`](https://caniuse.com/css-masks) | 96,3% | Gradient opacitetsmasker |

Observera: Webbläsarstödprocent är från caniuse.com från och med februari 2025 och representerar globala användningsstatistik. Funktioner med >95% stöd kan generellt användas utan alternativ i produktion. Funktioner med >90% stöd kan behöva alternativ beroende på din publik. Funktioner med <90% stöd bör användas med försiktighet och lämpliga alternativ.

## Se även

- [caniuse.com](https://caniuse.com/)
- [Varje caniuse.com-funktion](https://caniuse.com/ciu/index)
- [MDN Web Docs - Bilder i HTML](https://developer.mozilla.org/sv/docs/Learn/HTML/Multimedia_and_embedding/Images_in_HTML)
- [MDN Web Docs - Responsiva bilder](https://developer.mozilla.org/sv/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
- [Google Web Fundamentals - Bilder](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/image-optimization)
