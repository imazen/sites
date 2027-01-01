---
taskInputHash: bb426796bd498860
title: Ajouter l'option appuyer pour voir l'image en plein écran à une galerie
description: >-
  Comment ajouter une option appuyer pour voir l'image en plein écran à une
  galerie
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: fr
---
Pour ajouter une option "Appuyez pour voir l'image en plein écran" à une galerie, vous pouvez utiliser JavaScript et CSS pour créer un overlay qui affiche l'image en mode plein écran lorsque l'utilisateur clique dessus.

Voici une approche de base que vous pouvez utiliser :
1. Tout d'abord, créez un conteneur pour votre galerie et ajoutez toutes les images que vous souhaitez afficher.

```html
<div class="gallery">
  <img src="image1.jpg">
  <img src="image2.jpg">
  <img src="image3.jpg">
  <!-- ajoutez plus d'images ici -->
</div>
```


2. Ensuite, ajoutez un peu de CSS pour styliser la galerie et les images.

```css
.gallery {
  display: flex;
  flex-wrap: wrap;
}

.gallery img {
  width: 100%;
  height: auto;
  margin: 5px;
}
```


3. Maintenant, ajoutez un écouteur d'événements de clic à chaque image en utilisant JavaScript. Lorsque l'utilisateur clique sur une image, JavaScript créera un overlay et affichera l'image en mode plein écran.

```javascript
const gallery = document.querySelector('.gallery');
const images = gallery.querySelectorAll('img');

images.forEach((image) => {
  image.addEventListener('click', () => {
    // créer un overlay
    const overlay = document.createElement('div');
    overlay.classList.add('overlay');
    
    // créer un élément image
    const fullScreenImage = document.createElement('img');
    fullScreenImage.src = image.src;
    fullScreenImage.classList.add('full-screen-image');
    
    // ajouter l'élément image à l'overlay
    overlay.appendChild(fullScreenImage);
    
    // ajouter l'overlay à la page
    document.body.appendChild(overlay);
  });
});
```


4. Enfin, ajoutez un peu de CSS pour styliser l'overlay et l'image en plein écran.

```css
.overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.9);
  display: flex;
  justify-content: center;
  align-items: center;
}

.full-screen-image {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}
```



Avec ces étapes, vous devriez maintenant avoir une galerie qui permet aux utilisateurs de voir les images en mode plein écran en cliquant dessus.
