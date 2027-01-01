---
taskInputHash: ea919d6f459f6cc1
title: Bredd- och densitetsbeskrivare
description: Exempel på användning av bredd- och densitetsbeskrivare i `srcset`
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: sv
---
Förstå bredd (w) och densitet (x) beskrivare i `srcset`. Använd exempel och använd Markdown.

> `srcset` är ett HTML-attribut som tillåter utvecklare att tillhandahålla flera bildkällor med olika upplösningar eller pixeltätheter, och låter webbläsaren välja den lämpliga bilden baserat på enhetens skärmegenskaper. `srcset`-attributet använder en kombination av `URL` och `w` eller `x` beskrivare för att specificera bilderna.
## Bredd (`w`) beskrivare

> `w` beskrivaren används för att specificera bredden på en bild i pixlar. Den används när vi vill ge webbläsaren bildens dimensioner så att den kan välja rätt bild för det tillgängliga skärm utrymmet.

> Syntaxen för att använda `w` beskrivaren i `srcset` är som följer:

```html
<img src="small.jpg"
  srcset="small.jpg 500w,
          medium.jpg 1000w,
          large.jpg 2000w"
  alt="Exempelbild">
```



> I exemplet ovan har vi gett webbläsaren tre bilder och deras motsvarande bredder i pixlar. Webbläsaren väljer den bild med den närmaste bredden till det tillgängliga skärm utrymmet.
## Densitet (`x`) beskrivare

> `x` beskrivaren används för att specificera pixeltätheten av en bild, vilket är förhållandet mellan fysiska pixlar och CSS pixlar. Den används när vi vill ge webbläsaren olika versioner av samma bild med olika pixeltätheter.

> Syntaxen för att använda `x` beskrivaren i `srcset` är som följer:

```html
<img src="small.jpg"
  srcset="small.jpg 1x,
          medium.jpg 2x,
          large.jpg 3x"
  alt="Exempelbild">
```


> I exemplet ovan har vi gett webbläsaren tre bilder och deras motsvarande pixeltätheter. Webbläsaren kommer att välja den bild med den närmaste pixeltätheten till enhetens skärm.

> Observera att `w` och `x` beskrivarena kan användas tillsammans i samma `srcset`-attribut för att ge webbläsaren fler alternativ att välja mellan.
