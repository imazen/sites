---
taskInputHash: 4e96bebf26fbb5d7
title: Fonctionnalités clés des navigateurs
description: >-
  Une référence complète de la compatibilité des navigateurs pour les
  fonctionnalités HTML et CSS relatives aux images
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: fr
---
## Fonctionnalités de base des images réactives

| Fonctionnalité | Support | Description |
|----------------|---------|-------------|
| [`<picture>` element](https://caniuse.com/picture) | 97,29% | Conteneur pour plusieurs sources d'image avec des requêtes médias |
| Attributs `srcset` et `sizes` de `<img>`](https://caniuse.com/srcset) |  97,29% | Images réactives avec des descripteurs de largeur/densité |
| [CSS Image `image-set()`](https://caniuse.com/css-image-set) | 90,22%-97,09% | Images d'arrière-plan réactives en CSS |
| [Format WebP](https://caniuse.com/webp) | 96,82% | Format d'image moderne avec une excellente compression |
| [Format AVIF](https://caniuse.com/avif) | 94,59% | Format d'image de nouvelle génération avec une meilleure compression |
| [Format JPEG XL](https://caniuse.com/jpegxl) | 14,07% | Format extrêmement performant, atteindrait 96% si Google l'ajoutait à Chrome |
| [SVG de base](https://caniuse.com/svg) | 97,78% | Support des graphiques vectoriels |

## Chargement & Performance

| Fonctionnalité | Support | Description |
|----------------|---------|-------------|
| [`loading="lazy"`](https://caniuse.com/loading-lazy-attr) | 96,01% | Chargement différé natif des images |
| [`fetchpriority`](https://caniuse.com/mdn-html_elements_img_fetchpriority) | 91,15% | Contrôler la priorité de chargement des ressources |
| [`decoding="async"`](https://caniuse.com/mdn-html_elements_img_decoding) | 95,56% | Décodage asynchrone des images |
| [`content-visibility: auto`](https://caniuse.com/css-content-visibility) | 89,42% | Sauter le rendu des images hors écran |


## Fonctionnalités d'image CSS

| Fonctionnalité | Support | Description |
|----------------|---------|-------------|
| [`object-fit`](https://caniuse.com/object-fit) | 97,29% | Contrôler comment les images remplissent leur conteneur |
| [`object-position`](https://caniuse.com/object-position) | 97,29% | Contrôler la position de l'image dans le conteneur |
| [`aspect-ratio`](https://caniuse.com/mdn-css_properties_aspect-ratio) | 94,78% | Définir le rapport d'aspect pour les conteneurs d'images |
| [`image-orientation`](https://caniuse.com/css-image-orientation) | 96,58% | Respecter l'orientation EXIF |
| [`image-orientation: from-image`](https://caniuse.com/mdn-css_properties_image-orientation_from-image) | 95,35% | Orientation EXIF automatique |

## Fonctionnalités d'image d'arrière-plan CSS

| Fonctionnalité | Support | Description |
|----------------|---------|-------------|
| [`background-size:`](https://caniuse.com/css-background-size) | 96,68% | Ajuster la taille de(s) image(s) d'arrière-plan par rapport à l'origine de l'arrière-plan |
| [`background-origin`](https://caniuse.com/mdn-css_properties_background-origin) | 96,68% | Définit ce à quoi le background-size, -clip, etc est relatif |
| [`background images`](https://caniuse.com/mdn-css_properties_background-image_multiple_backgrounds) | 96,68% | Images d'arrière-plan multiples |
| [`background-blend-mode`](https://caniuse.com/css-backgroundblendmode) | 97,14% | Mélanger plusieurs arrière-plans |

## Rendu d'image

| Fonctionnalité | Support | Description |
|----------------|---------|-------------|
| [`image-rendering: auto`](https://caniuse.com/css-image-rendering) | 96,15% | Contrôler la qualité de mise à l'échelle de l'image |
| [`image-rendering: pixelated`](https://caniuse.com/mdn-css_properties_image-rendering_pixelated) | 96% | Suggérer un rendu pixélisé |
| [`image-rendering: crisp-edges`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 19,98% + 76,17% = 96,15% | Suggérer un rendu plus net/plus précis |
| [`image-rendering: -webkit-optimize-contrast`](https://caniuse.com/mdn-css_properties_image-rendering_crisp-edges) | 76,17% + 19,98% = 96,15% | (alias) Suggérer un rendu plus net/plus précis |
| [`image-rendering: smooth`](https://caniuse.com/mdn-css_properties_image-rendering_smooth) | 2,36% | |

## Modes de mélange & Composition

| Fonctionnalité | Support | Description |
|----------------|---------|-------------|
| [`mix-blend-mode`](https://caniuse.com/css-mix-blend-mode) | 79,58-97,1% | Mélanger avec les éléments en dessous |
| [`background-blend-mode`](https://caniuse.com/css-background-blend-mode) | 97,14% | Mélanger plusieurs arrière-plans |
| [`isolation`](https://caniuse.com/css-isolation) | 96,11% | Contrôler le contexte de mélange |


## Bordures & Effets d'image

| Fonctionnalité | Support | Description |
|----------------|---------|-------------|
| [`border-radius`](https://caniuse.com/border-radius) | 97,74% | Coins arrondis sur les images |
| [`box-shadow`](https://caniuse.com/css-boxshadow) | 97,74% | Ombres portées et effets de lueur |
| [`backdrop-filter`](https://caniuse.com/css-backdrop-filter) | 90,07-96,72% | Flou/effets derrière les éléments |
| [`mask-image`](https://caniuse.com/css-masks) | 92,47-97,33% | Masquage de formes complexes |
| [`clip-path`](https://caniuse.com/css-clip-path) | 96,69% | Recadrer à la forme/chemin |
| [`filter`](https://caniuse.com/css-filters) | 97,16% | Filtres visuels (flou, luminosité, contraste, ombre portée, niveaux de gris, rotation des teintes, inversion, opacité, sépia et saturation) |
| [`will-change`](https://caniuse.com/will-change) | 97,17% | Rarement utilisé, principalement utile pour l'optimisation des animations |


## Image

## Fonctionnalités SVG

| Fonctionnalité | Support | Description |
|----------------|---------|-------------|
| [SVG de base](https://caniuse.com/svg) | 97,78% | Support des graphiques vectoriels |
| [Filtres SVG](https://caniuse.com/svg-filters) | 97,74% | Effets visuels avancés |
| [SVG dans `<img>`](https://caniuse.com/svg-img) | 97,78% | Utiliser SVG comme source d'image |
| [Favicons SVG](https://caniuse.com/link-icon-svg) | 77,63% | Favicons vectoriels |
| [`<use>` element](https://caniuse.com/mdn-svg_elements_use) | 96,65% | Réutiliser les éléments SVG |
| [Masques SVG](https://caniuse.com/svg-masks) | 96,21% | Effets de masquage complexes |
| [SVG comme arrière-plan CSS](https://caniuse.com/svg-css) | 97,78% | Arrière-plans vectoriels |

## Dégradés CSS

| Fonctionnalité | Support | Description |
|----------------|---------|-------------|
| [`linear-gradient()`](https://caniuse.com/css-gradients) | 97,67% | Transitions de couleurs linéaires |
| [`radial-gradient()`](https://caniuse.com/css-gradients) | 97,67% | Transitions de couleurs radiales |
| [`conic-gradient()`](https://caniuse.com/css-conic-gradients) | 96,67% | Transitions de couleurs circulaires |
| [`mask-image: linear-gradient()`](https://caniuse.com/css-masks) | 96,3% | Masques d'opacité en dégradé |


Note : Les pourcentages de support des navigateurs proviennent de caniuse.com en février 2025 et représentent les statistiques d'utilisation mondiale. Les fonctionnalités avec un support de >95% peuvent généralement être utilisées sans solutions de secours en production. Les fonctionnalités avec un support de >90% peuvent nécessiter des solutions de secours selon votre public. Les fonctionnalités avec un support de <90% doivent être utilisées avec précaution et avec des solutions de secours appropriées.

## Voir aussi

- [caniuse.com](https://caniuse.com/)
- [Toutes les fonctionnalités caniuse.com](https://caniuse.com/ciu/index)
- [MDN Web Docs - Images en HTML](https://developer.mozilla.org/fr/docs/Learn/HTML/Multimedia_and_embedding/Images_in_HTML)
- [MDN Web Docs - Images réactives](https://developer.mozilla.org/fr/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
- [Fondamentaux du Web Google - Images](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/image-optimization)
