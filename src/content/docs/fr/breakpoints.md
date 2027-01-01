---
taskInputHash: 24171bf894e95323
title: Points de rupture et images
description: Pourquoi certains (mais pas tous) points de rupture comptent pour vos images
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: fr
---
### Contexte

Les petits écrans et les grands moniteurs nécessitent des mises en page différentes. Pour les besoins de `srcset` et `sizes`, nous devons savoir à quel moment la mise en page change.

Les développeurs web doivent décider quoi réduire, masquer ou déplacer sur de petits écrans - ou plus communément, quoi étendre, révéler ou ajouter sur de grands écrans. Ils ont aussi très peu d'informations à leur disposition. L'utilisateur est-il sur une tablette ou un téléphone en mode paysage - ou une petite fenêtre de navigateur ?

Nous devons choisir une largeur de fenêtre d'affichage arbitraire où la mise en page change. C'est ce qu'on appelle un **point de rupture**. C'est un nombre arbitraire de pixels CSS ([pas de pixels de l'appareil](/fr/pixels-not-pixels)). Polypane a un [excellent article](https://polypane.app/blog/the-breakpoints-we-tested-in-2021-and-the-ones-to-test-in-2022/#the-breakpoints-to-develop-on-in-2023) sur les points de rupture couramment utilisés.

Certaines images (comme les logos, les icônes ou les boutons) pourraient être immunisées contre les changements de mise en page causés par ces points de rupture (et être à l'aise avec [les descripteurs de densité srcset](/fr/density-descriptors)).

Les images du contenu principal seront limitées par la taille de leur conteneur. Typiquement, la zone de contenu principal d'une page sera limitée à une certaine largeur sur les plus grands écrans, une `max-width`, mais sur les petits écrans, la zone de contenu principal remplira toute la fenêtre d'affichage.

Si vous avez plus d'une colonne à certains points de rupture, il deviendra plus difficile de calculer les règles de dimensionnement effectives, puisque le pourcentage de la largeur de la fenêtre d'affichage que l'image occupe changera.

### La méthode facile

Cela dit, ne compliquez pas trop les choses. Vous vous en sortirez probablement très bien avec l'approximation suivante :

1. À quelle taille la colonne principale (ou le conteneur de l'image) cesse-t-elle de croître ? Jusqu'à cette largeur de fenêtre d'affichage, nous pouvons utiliser `100vw` pour l'attribut `sizes` de l'image afin de dire que l'image occupe 100% de la largeur de la fenêtre d'affichage.  
2. Quelle est la largeur maximale que ce conteneur atteint jamais ? Nous pouvons définir cela comme une `width` fixe pour tout le reste.

Si votre réponse à la 1 était 700px et votre réponse à la 2 était 800px, vous pouvez utiliser l'attribut `sizes` suivant :

```html
<!-- Ce sont des pixels CSS, pas des pixels de l'appareil ou des pixels d'image. -->
<img [...] sizes="(max-width: 700px) 100vw, 800px"  />
```

> Vous penseriez que le navigateur pourrait gérer correctement tous ces calculs pour nous en se basant sur le CSS. Malheureusement, les navigateurs sont agressivement prompts à choisir une URL d'image *avant* que les feuilles de styles ne soient téléchargées. Nous devons donc faire les calculs nous-mêmes, et c'est bien fait pour eux si nous ne le faisons pas parfaitement.
