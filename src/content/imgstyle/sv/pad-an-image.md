---
taskInputHash: 05d9f0d7fbed602b
title: >-
  Översätt även noggrant titeln och beskrivningen för artikeln; använd inte &
  eller < eller >
   Fyll ut en bild
description: >-
  Hur man fyller ut en bild med hjälp av css och bildförhållande för att
  centrera
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: sv
---
Så här kan du använda CSS och bildförhållande för att centrera och fylla ut en bild:
1. Först måste du omsluta din bild i ett behållarelement, som en `<div>` eller `<figure>`. Detta gör det möjligt för dig att tillämpa stilar på behållaren som kommer att påverka bilden inuti.
2. Ställ in behållarens `position`-egenskap till `relative`. Detta tillåter dig att positionera bilden inuti behållaren.
3. Lägg till ett `::after`-pseudo-element till behållaren. Detta kommer att användas för att bibehålla bildens bildförhållande och skapa utfyllnad.
4. Ställ in `content`-egenskapen för `::after`-pseudo-elementet till en tom sträng. Detta är nödvändigt för att skapa elementet.
5. Ställ in `padding-bottom`-egenskapen för `::after`-pseudo-elementet till ett procentvärde som motsvarar bildens bildförhållande. Till exempel, om din bild har ett bildförhållande på 4:3, skulle du ställa in utfyllningen till `75%` (eftersom 3/4 = 0.75). Detta kommer att skapa utfyllningen under bilden.
6. Ställ in `position`-egenskapen för `::after`-pseudo-elementet till `absolute`. Detta kommer att positionera elementet inom behållaren.
7. Ställ in `top`, `left`, `bottom` och `right`-egenskaperna för `::after`-pseudo-elementet till `0`. Detta kommer att göra så att elementet fyller behållaren och skapar utfyllningen.
8. Till sist, ställ in `position`-egenskapen för själva bilden till `absolute`. Detta kommer att möjliggöra att centrera bilden inom behållaren med `top`, `left`, `bottom` och `right`-egenskaperna.

Här är ett exempel på CSS-koden du skulle använda för att centrera och fylla ut en bild med ett bildförhållande på 4:3:

```css
.container {
  position: relative;
  width: 100%;
}

.container::after {
  content: "";
  display: block;
  padding-bottom: 75%; /* 4:3 bildförhållande */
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

I det här exemplet är `.container`-elementet behållaren för bilden. `::after` pseudo-elementet används för att skapa utfyllningen och bibehålla bildens bildförhållande. `img`-elementet är inställt på `position: absolute` så att det kan centras inom behållaren med hjälp av `top`, `left`, `bottom` och `right`-egenskaperna.

Genom att ställa in `max-width` och `max-height`-egenskaperna för bilden till `100%`, kommer bilden att skalas för att passa det tillgängliga utrymmet medan den bibehåller sitt bildförhållande. Detta innebär att utfyllningen som skapats av `::after`-pseudo-elementet alltid kommer att vara proportionerlig med bildens storlek.
