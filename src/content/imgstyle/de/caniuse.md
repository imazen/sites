---
taskInputHash: 1c4ca36294684570
title: Wichtige Browserfunktionen
description: >-
  Eine umfassende Referenz zur Browserkompatibilität für bildbezogene HTML- und
  CSS-Funktionen
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---
## Kernfunktionen für responsive Bilder

| Funktion | Unterstützung | Beschreibung |
|----------|---------------|--------------|
| [`<picture>`-Element](https://caniuse.com/picture) | 97,29% | Container für mehrere Bildquellen mit Media Queries |
| [`<img>`-Attribute `srcset` und `sizes`](https://caniuse.com/srcset) | 97,29% | Responsive Bilder mit Breiten-/Dichtebeschreibungen |
| [CSS-Bild `image-set()`](https://caniuse.com/css-image-set) | 90,22%-97,09% | Responsive Hintergrundbilder in CSS |
| [WebP-Format](https://caniuse.com/webp) | 96,82% | Modernes Bildformat mit exzellenter Kompression |
| [AVIF-Format](https://caniuse.com/avif) | 94,59% | Next-Gen Bildformat mit überlegener Kompression |
| [JPEG XL-Format](https://caniuse.com/jpegxl) | 14,07% | Unglaublich fähiges Format, würde 96% erreichen, wenn Google es zu Chrome hinzufügen würde |
| [Basis SVG](https://caniuse.com/svg) | 97,78% | Unterstützung für Vektorgrafiken |

## Laden & Leistung

| Funktion | Unterstützung | Beschreibung |
|----------|---------------|--------------|
| [`loading="lazy"`](https://caniuse.com/loading-lazy-attr) | 96,01% | Native Bildverzögerung beim Laden |
| [`fetchpriority`](https://caniuse.com/mdn-html_elements_img_fetchpriority) | 91,15% | Steuerung der Ressourcenvorrangreihenfolge beim Laden |
| [`decoding="async"`](https://caniuse.com/mdn-html_elements_img_decoding) | 95,56% | Asynchrones Bilddekodieren |
| [`content-visibility: auto`](https://caniuse.com/css-content-visibility) | 89,42% | Überspringen des Renderns von Bildern außerhalb des Bildschirms |

## CSS-Bildfunktionen

| Funktion | Unterstützung | Beschreibung |
|----------|---------------|--------------|
| [`object-fit`](https://caniuse.com/object-fit) | 97,29% | Steuerung, wie Bilder ihren Container ausfüllen |
| [`object-position`](https://caniuse.com/object-position) | 97,29% | Steuerung der Bildposition innerhalb des Containers |
| [`aspect-ratio`](https://caniuse.com/mdn-css_properties_aspect-ratio) | 94,78% | Festlegen des Seitenverhältnisses für Bildcontainer |
| [`image-orientation`](https://caniuse.com/css-image-orientation) | 96,58% | Berücksichtigung der EXIF-Ausrichtung |
| [`image-orientation: from-image`](https://caniuse.com/mdn-css_properties_image-orientation_from-image) | 95,35% | Automatische EXIF-Ausrichtung |

## CSS-Hintergrundbildfunktionen

| Funktion | Unterstützung | Beschreibung |
|----------|---------------|--------------|
| [`background-size: `](https://caniuse.com/css-background-size) | 96,68% | Anpassung der Größe der Hintergrundbilder relativ zu background-origin |
| [`background-origin`](https://caniuse.com/mdn-css_properties_background-origin) | 96,68% | Festlegung, worauf background-size, -clip usw. relativ ist |
| [`background images`](https://caniuse.com/mdn-css_properties_background-image_multiple_backgrounds) | 96,68% | Mehrere Hintergrundbilder |
| [`background-blend-mode`](https://caniuse.com/css-backgroundblendmode) | 97,14% | Vermischung mehrerer Hintergründe |

## Bildwiedergabe

| Funktion | Unterstützung | Beschreibung |
|----------|---------------|--------------|
| [`image-rendering: auto`](https://caniuse.com/css-image-rendering) | 96,15% | Steuerung der Bildskalierungsqualität |
| [`image-rendering: pixelated`](https://caniuse.com/mdn-css_properties_image-rendering_pixelated) | 96% | Hinweis auf pixelisierte Wiedergabe |
| [`image-rendering: crisp-edges`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 19,98% + 76,17% = 96,15% | Hinweis auf schärfere/klarere Wiedergabe |
| [`image-rendering: -webkit-optimize-contrast`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 76,17% + 19,98% = 96,15% | (Alias) Hinweis auf schärfere/klarere Wiedergabe |
| [`image-rendering: smooth`](https://caniuse.com/mdn-css_properties_image-rendering_smooth) | 2,36% | |

## Mischmodi & Kompositing

| Funktion | Unterstützung | Beschreibung |
|----------|---------------|--------------|
| [`mix-blend-mode`](https://caniuse.com/css-mix-blend-mode) | 79,58-97,1% | Vermischung mit darunterliegenden Elementen |
| [`background-blend-mode`](https://caniuse.com/css-background-blend-mode) | 97,14% | Vermischung mehrerer Hintergründe |
| [`isolation`](https://caniuse.com/css-isolation) | 96,11% | Steuerung des Mischkontexts |

## Bildrahmen & Effekte

| Funktion | Unterstützung | Beschreibung |
|----------|---------------|--------------|
| [`border-radius`](https://caniuse.com/border-radius) | 97,74% | Abgerundete Ecken bei Bildern |
| [`box-shadow`](https://caniuse.com/css-boxshadow) | 97,74% | Schatten und Leuchteffekte |
| [`backdrop-filter`](https://caniuse.com/css-backdrop-filter) | 90,07-96,72% | Unschärfe/Effekte hinter Elementen |
| [`mask-image`](https://caniuse.com/css-masks) | 92,47-97,33% | Komplexe Formmaskierung |
| [`clip-path`](https://caniuse.com/css-clip-path) | 96,69% | Zuschneiden auf Form/Pfad |
| [`filter`](https://caniuse.com/css-filters) | 97,16% | Visuelle Filter (Unschärfe, Helligkeit, Kontrast, Schlagschatten, Graustufen, Farbton-Drehung, Invertierung, Deckkraft, Sepia und Sättigung) |
| [`will-change`](https://caniuse.com/will-change) | 97,17% | Selten benutzt, hauptsächlich für Animationsoptimierung hilfreich |

## SVG-Funktionen

| Funktion | Unterstützung | Beschreibung |
|----------|---------------|--------------|
| [Basis SVG](https://caniuse.com/svg) | 97,78% | Unterstützung für Vektorgrafiken |
| [SVG-Filter](https://caniuse.com/svg-filters) | 97,74% | Erweiterte visuelle Effekte |
| [SVG in `<img>`](https://caniuse.com/svg-img) | 97,78% | Verwendung von SVG als Bildquelle |
| [SVG-Favicons](https://caniuse.com/link-icon-svg) | 77,63% | Vektor-Favicons |
| [`<use>`-Element](https://caniuse.com/mdn-svg_elements_use) | 96,65% | Wiederverwendung von SVG-Elementen |
| [SVG-Masken](https://caniuse.com/svg-masks) | 96,21% | Komplexe Maskeneffekte |
| [SVG als CSS-Hintergrund](https://caniuse.com/svg-css) | 97,78% | Vektor-Hintergründe |

## CSS-Verläufe

| Funktion | Unterstützung | Beschreibung |
|----------|---------------|--------------|
| [`linear-gradient()`](https://caniuse.com/css-gradients) | 97,67% | Lineare Farbverläufe |
| [`radial-gradient()`](https://caniuse.com/css-gradients) | 97,67% | Radiale Farbverläufe |
| [`conic-gradient()`](https://caniuse.com/css-conic-gradients) | 96,67% | Kreisförmige Farbverläufe |
| [`mask-image: linear-gradient()`](https://caniuse.com/css-masks) | 96,3% | Verlaufsdeckkraftmasken |

Hinweis: Die Browser-Unterstützungsprozentsätze stammen von caniuse.com, Stand Februar 2025, und repräsentieren globale Nutzungsstatistiken. Funktionen mit >95% Unterstützung können in der Regel ohne Rückfallebenen in der Produktion verwendet werden. Funktionen mit >90% Unterstützung benötigen möglicherweise Rückfallebenen abhängig von Ihrem Publikum. Funktionen mit <90% Unterstützung sollten mit Vorsicht und passenden Rückfallebenen verwendet werden.

## Siehe auch

- [caniuse.com](https://caniuse.com/)
- [Jede Funktion auf caniuse.com](https://caniuse.com/ciu/index)
- [MDN Web Docs - Bilder in HTML](https://developer.mozilla.org/de/docs/Learn/HTML/Multimedia_and_embedding/Images_in_HTML)
- [MDN Web Docs - Responsive Bilder](https://developer.mozilla.org/de/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
- [Google Web Fundamentals - Bilder](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/image-optimization)
