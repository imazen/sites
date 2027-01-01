---
taskInputHash: 7e00602c8a9a81ab
title: Brytpunkter och bilder
description: Varför vissa (men inte alla) brytpunkter är viktiga för dina bilder
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: sv
---
### Bakgrund

Små skärmar och stora bildskärmar behöver olika layout. För `srcset` och `sizes` behöver vi veta vid vilken punkt layouten ändras.

Webbutvecklare måste bestämma vad som ska krympas, döljas eller flyttas på mindre skärmar - eller oftare vad som ska expanderas, avslöjas eller läggas till på större skärmar. De har också mycket lite information att gå på. Är användaren på en surfplatta eller en telefon i liggande läge - eller ett litet webbläsarfönster?

Vi måste välja en godtycklig viewportbredd där layouten förändras. Detta kallas för en **brytpunk**. Det är ett godtyckligt antal CSS-pixlar ([inte enhetspixlar](/sv/pixels-not-pixels)). Polypane har en [utmärkt artikel](https://polypane.app/blog/the-breakpoints-we-tested-in-2021-and-the-ones-to-test-in-2022/#the-breakpoints-to-develop-on-in-2023) om vanliga brytpunkter.

Vissa bilder (som logotyper eller ikoner eller knappar) kan vara immuna mot de layoutskift som orsakas av dessa brytpunkter (och fungera fint med [srcset densitetsbeskrivare](/sv/density-descriptors)).

Huvudinnehållsbilder kommer att begränsas av storleken på deras behållare. Vanligtvis kommer huvudinnehållsområdet på en sida att begränsas till en viss bredd på de största skärmarna, en `max-width`, men på små skärmar kommer huvudinnehållsområdet att fylla hela vyn.

Om du har mer än en kolumn vid vissa brytpunkter blir det svårare att beräkna effektiva storleksregler, eftersom procentandelen av viewportens bredd som bilden upptar kommer att ändras.

### Den enkla metoden

Med det sagt, överdriv inte detta. Du kommer förmodligen att vara mycket bekväm med följande approximation:

1. Vid vilken storlek slutar huvudkolumnen (eller bildens behållare) att växa? Upp till den viewportbredden kan vi använda `100vw` för bildens `sizes`-attribut för att säga att bilden upptar 100% av viewportens bredd.  
2. Vad är den maximala bredd som behållaren någonsin uppnår? Vi kan ställa in det som en fast `width` för allt annat.

Om ditt svar på 1 var 700px och ditt svar på 2 var 800px, kan du använda följande `sizes`-attribut:

```html
<!-- Dessa är CSS-pixlar, inte enhetspixlar eller bildpixlar. -->
<img [...] sizes="(max-width: 700px) 100vw, 800px"  />
```

> Man skulle tro att webbläsaren kunde hantera alla dessa beräkningar åt oss baserat på CSS. Tyvärr, webbläsare är aggressivt ivriga att välja en bild-URL *innan* stilmallarna har laddats ner. Så vi måste göra beräkningarna själva, och det tjänar dem rätt om vi inte får det perfekt.
