---
taskInputHash: 2761d223a5dc9181
title: Exempel på hur man använder `<picture>`-elementet
description: >-
  Ger exempel på användning av `<picture>`-elementet för responsiva bilder,
  konstinriktning och olika bildformat
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: sv
---
Här är några exempel på hur man använder `<picture>`-elementet och deras förklaringar:

1\. Exempel för responsiva bilder:

```html
<picture>
  <source srcset="image-large.jpg" media="(min-width: 768px)" />
  <source srcset="image-medium.jpg" media="(min-width: 480px)" />
  <img src="image-small.jpg" alt="En bild" />
</picture>
```

Förklaring: I detta exempel används `<picture>`-elementet för att erbjuda olika bildkällor för olika skärmstorlekar. `<source>`-elementen anger de olika bildkällorna med hjälp av "srcset"-attributet och "media"-attributet för att specificera de villkor under vilka varje källa ska användas. `<img>`-elementet används som en reservlösning för äldre webbläsare eller när villkoren som anges i `<source>`-elementen inte är uppfyllda.

2\. Exempel för konstinriktning:

```html
<picture>
  <source srcset="image-wide.jpg" media="(orientation: landscape)" />

  <img src="image-portrait.jpg" alt="En bild" />
</picture>
```

Förklaring: I detta exempel används `<picture>`-elementet för att erbjuda olika bildkällor beroende på enhetens orientering. `<source>`-elementet med "media"-attributet satt till "(orientation: landscape)" anger en bildkälla för breda skärmar, medan `<img>`-elementet anger en bildkälla för porträttskärmar.

3\. Exempel för olika bildformat:

```html
<picture>
  <source srcset="image.webp" type="image/webp" />

  <source srcset="image.png" type="image/png" />

  <img src="image.jpg" alt="En bild" />
</picture>
```

Förklaring: I detta exempel används `<picture>`-elementet för att erbjuda olika bildkällor för olika bildformat. `<source>`-elementen anger olika bildkällor med hjälp av "srcset"-attributet och "type"-attributet för att specificera bildformatet. `<img>`-elementet används som en reservlösning för äldre webbläsare som inte stödjer `<picture>`-elementet.

## Brytpunkter

I responsiv design används brytpunkter för att definiera när layouten på en webbplats eller applikation ska ändras baserat på storleken på viewporten. Brytpunkter definieras vanligtvis med hjälp av media queries i CSS, som tillämpar olika stilar beroende på skärmbredd. Dessa brytpunkter kan användas tillsammans med `<picture>`-elementet för att tillhandahålla olika bildkällor för olika skärmstorlekar.

Till exempel, i det första exemplet ovan, använde vi `media`-attributet för att specificera skärmbredden under vilken varje källa ska användas. När skärmbredden är större än eller lika med 768 pixlar kommer `image-large.jpg`-källan att användas; när skärmbredden är större än eller lika med 480 pixlar men mindre än 768 pixlar kommer `image-medium.jpg`-källan att användas; och när skärmbredden är mindre än 480 pixlar kommer `image-small.jpg`-källan att användas. Detta tillåter oss att leverera bilder med lämplig storlek för varje enhet, vilket minskar sidans laddningstid och förbättrar användarupplevelsen.

Brytpunkter kan definieras vid vilken skärmstorlek som helst, och flera brytpunkter kan användas för att skapa layouter som svarar på ett brett utbud av enheter. Genom att kombinera brytpunkter med `<picture>`-elementet kan du skapa flexibla och responsiva designer som ser bra ut på vilken enhet som helst.
