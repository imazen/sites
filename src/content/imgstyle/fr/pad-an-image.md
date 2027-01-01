---
taskInputHash: 4e7d94f43da7c2e0
title: Ajouter un remplissage à une image
description: >-
  Comment ajouter un remplissage à une image en utilisant CSS et le ratio
  d'aspect pour centrer
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: fr
---
Voici comment vous pouvez utiliser CSS et le ratio d'aspect pour centrer et ajouter un remplissage à une image : 
1. Tout d'abord, vous devez envelopper votre image dans un élément conteneur, tel qu'un `<div>` ou un `<figure>`. Cela vous permettra d'appliquer des styles au conteneur qui affecteront l'image à l'intérieur. 
2. Définissez la propriété `position` du conteneur à `relative`. Cela vous permettra de positionner l'image à l'intérieur du conteneur. 
3. Ajoutez un pseudo-élément `::after` au conteneur. Cela sera utilisé pour maintenir le ratio d'aspect de l'image et créer le remplissage. 
4. Définissez la propriété `content` du pseudo-élément `::after` à une chaîne vide. C'est nécessaire pour créer l'élément. 
5. Réglez la propriété `padding-bottom` du pseudo-élément `::after` à une valeur en pourcentage qui correspond au ratio d'aspect de l'image. Par exemple, si votre image a un ratio d'aspect de 4:3, vous devrez régler le remplissage à `75%` (puisque 3/4 = 0.75). Cela créera le remplissage sous l'image. 
6. Définissez la propriété `position` du pseudo-élément `::after` à `absolute`. Cela positionnera l'élément à l'intérieur du conteneur. 
7. Réglez les propriétés `top`, `left`, `bottom`, et `right` du pseudo-élément `::after` à `0`. Cela fera en sorte que l'élément remplisse le conteneur, créant le remplissage. 
8. Enfin, définissez la propriété `position` de l'image elle-même à `absolute`. Cela vous permettra de centrer l'image à l'intérieur du conteneur en utilisant les propriétés `top`, `left`, `bottom`, et `right`.

Voici un exemple de code CSS que vous utiliseriez pour centrer et ajouter un remplissage à une image avec un ratio d'aspect de 4:3 :

```css
.container {
  position: relative;
  width: 100%;
}

.container::after {
  content: "";
  display: block;
  padding-bottom: 75%; /* ratio d'aspect 4:3 */
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
}

img {
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
  margin: auto;
  max-width: 100%;
  max-height: 100%;
}
```

Dans cet exemple, l'élément `.container` est le conteneur pour l'image. Le pseudo-élément `::after` est utilisé pour créer le remplissage et maintenir le ratio d'aspect de l'image. L'élément `img` est défini avec `position: absolute` afin qu'il puisse être centré à l'intérieur du conteneur en utilisant les propriétés `top`, `left`, `bottom`, et `right`.

En définissant les propriétés `max-width` et `max-height` de l'image à `100%`, l'image évoluera pour s'adapter à l'espace disponible tout en conservant son ratio d'aspect. Cela signifie que le remplissage créé par le pseudo-élément `::after` sera toujours proportionnel à la taille de l'image.
