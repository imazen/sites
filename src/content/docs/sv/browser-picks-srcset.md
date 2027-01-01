---
taskInputHash: c1073211ef9c897c
title: Hur webbläsaren väljer
description: Hur webbläsaren väljer mellan bilder som anges i srcset-attributet
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: sv
---
Hur väljer webbläsaren mellan bilder som anges i `srcset`-attributet? Här är en steg-för-steg-guide med exempel för både bredd- och täthetsspecifikationer och hur webbläsaren bestämmer baserat på enhet och vyport.

- När du använder `srcset`-attributet i HTML, använder webbläsaren en uppsättning regler för att välja den mest lämpliga bilden från en lista med källor som tillhandahålls. Dessa regler beror på både enhetens displayegenskaper (upplösning, pixeltäthet) och viewportens storlek. `srcset`-attributet låter dig specificera olika bilder baserade på bredd (med `w`-deskriptor) eller pixeltäthet (med `x`-deskriptor). Låt oss gå igenom varje fall med exempel.

1\. Breddeskriptor (`w`):

Anta att vi har följande `srcset`-attribut:

```html

<img src="example-small.jpg" srcset="example-small.jpg 400w, example-medium.jpg 800w, example-large.jpg 1600w" alt="Exempelbild">

```

Webbläsaren följer dessa steg:

a. Bestäm enhetens DPR (Device Pixel Ratio). Till exempel har en standarddisplay en DPR på 1, medan en högupplöst (Retina) display har en DPR på 2 eller högre.

b. Beräkna den effektiva bredden för varje bild i `srcset`. Multiplicera breddeskriptor med DPR. För en enhet med en DPR på 1:

- example-small.jpg: 400 \* 1 = 400px

- example-medium.jpg: 800 \* 1 = 800px

- example-large.jpg: 1600 \* 1 = 1600px

c. Jämför de effektiva bredderna med viewportens bredd. Anta att viewportens bredd är 420px. Webbläsaren kommer att välja den minsta bilden med en effektiv bredd som är större än eller lika med viewportens bredd. I detta fall kommer den att välja `example-medium.jpg`.

1\. Pixeldensitetsdeskriptor (`x`):

Anta att vi har följande `srcset`-attribut:

```html

<img src="example-1x.jpg" srcset="example-1x.jpg 1x, example-2x.jpg 2x, example-3x.jpg 3x" alt="Exempelbild">

```

Webbläsaren följer dessa steg:

a. Bestäm enhetens DPR (Device Pixel Ratio). Till exempel har en standarddisplay en DPR på 1, medan en högupplöst (Retina) display har en DPR på 2 eller högre.

b. Jämför enhetens DPR med `x`-deskriptorerna i `srcset`. I detta fall har vi tre bilder med följande deskriptorer:

- example-1x.jpg: 1x

- example-2x.jpg: 2x

- example-3x.jpg: 3x

c. Välj bilden med den `x`-deskriptor som ligger närmast enhetens DPR. För en enhet med en DPR på 1 kommer webbläsaren att välja `example-1x.jpg`. För en enhet med en DPR på 2 kommer den att välja `example-2x.jpg`, och så vidare.

Det är viktigt att notera att du även kan använda `sizes`-attributet i kombination med `srcset`-attributet för att ge mer information om hur bilden kommer att visas vid olika viewportbredder. Detta är särskilt användbart när du använder breddeskriptor (`w`). Här är ett exempel:

```html

<img src="example-small.jpg" srcset="example-small.jpg 400w, example-medium.jpg 800w, example-large.jpg 1600w" sizes="(max-width: 480px) 100vw, (max-width: 960px) 50vw,

```
