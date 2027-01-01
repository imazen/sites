---
taskInputHash: 8fafbd397da221ec
title: Lägg till tryck för att se fullskärmsbild i ett galleri
description: >-
  Hur du lägger till ett alternativ för tryck för att se fullskärmsbild i ett
  galleri
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: sv
---
För att lägga till ett alternativ "Tryck för att se fullskärmsbild" till ett galleri kan du använda JavaScript och CSS för att skapa en overlay som visar bilden i fullskärmsläge när användaren trycker på den.

Här är en grundläggande metod du kan använda:
1. Först, skapa en behållare för ditt galleri och lägg till alla bilder du vill visa.

```html
<div class="gallery">
  <img src="image1.jpg">
  <img src="image2.jpg">
  <img src="image3.jpg">
  <!-- lägg till fler bilder här -->
</div>
```


2. Nästa steg är att lägga till lite CSS för att styla galleriet och bilderna.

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


3. Nu, lägg till en klickhändelselyssnare till varje bild med JavaScript. När användaren klickar på en bild, kommer JavaScript att skapa en overlay och visa bilden i fullskärmsläge.

```javascript
const gallery = document.querySelector('.gallery');
const images = gallery.querySelectorAll('img');

images.forEach((image) => {
  image.addEventListener('click', () => {
    // skapa overlay
    const overlay = document.createElement('div');
    overlay.classList.add('overlay');
    
    // skapa bildelement
    const fullScreenImage = document.createElement('img');
    fullScreenImage.src = image.src;
    fullScreenImage.classList.add('full-screen-image');
    
    // lägg till bildelement till overlay
    overlay.appendChild(fullScreenImage);
    
    // lägg till overlay på sidan
    document.body.appendChild(overlay);
  });
});
```


4. Slutligen, lägg till lite CSS för att styla overlayen och fullskärmsbilden.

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



Med dessa steg bör du nu ha ett galleri som tillåter användare att se bilder i fullskärmsläge genom att trycka på dem.
