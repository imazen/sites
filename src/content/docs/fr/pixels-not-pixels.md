---
taskInputHash: 07d74e27484c8adc
title: px ≠ pixels
description: Pixels d'appareil ≠ pixels de navigateur ≠ pixels d'image
sidebar_sort_priority: 900
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: fr
---
### Les pixels des appareils ≠ les px des navigateurs ≠ les px des images

Grâce à Apple, les pixels CSS et HTML (`px`) **correspondent presque toujours à plusieurs pixels d'appareil/imprimante**. Le devicePixelRatio sur mon téléphone est de 3,875 ; [et le vôtre ?](https://whatismyviewport.com/)

Le devicePixelRatio de mon ordinateur de bureau change selon le zoom du navigateur, mais il est par défaut de 1,5 (mon `Système > Affichage > Échelle` est à 150%, après tout).

Les fichiers d'images (à l'exception des SVG) se décodent en une grille de pixels. **Il est extrêmement difficile d'afficher les pixels d'image parfaitement à un ratio de 1:1 avec les pixels de l'appareil - mais avec `srcset`, vous pouvez vous en approcher**, et un peu de Javascript peut ajuster la taille de l'élément html après le chargement si vous avez de véritables raisons justifiées d'avoir besoin de ce mappage parfait, bien que de tels arts interdits ne soient pas révélés ici.

> Les autres [unités absolues (po, pc, pt, mm, cm, Q)](https://developer.mozilla.org/fr/docs/Web/CSS/length) sont définies en termes de nombre de pixels CSS et prétendent que tout est à 96dpi. Les développeurs évitent les unités absolues car il est généralement préférable d'utiliser des unités dérivées de la taille de police ou des dimensions du viewport/conteneur. Des unités dépareillées peuvent casser une mise en page si l'utilisateur ajuste son multiplicateur `Accessibilité > Taille du texte`, zoome le navigateur, ou pivote son appareil. Inutile de dire que vous devriez faire toutes ces choses avant de livrer votre site.
