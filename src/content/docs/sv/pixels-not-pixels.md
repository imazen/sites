---
taskInputHash: b91e8350f8d2d38a
title: px ≠ pixlar
description: Enhetspixlar ≠ webbläsar-pixlar ≠ bild-pixlar
sidebar_sort_priority: 900
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: sv
---
### Enhetspixlar ≠ webbläsar-px ≠ bild-px

Tack vare Apple, CSS och HTML-pixlar (`px`) **motsvarar nästan alltid flera enhets-/skrivarpixlar**. Enhetens pixeltäthet på min telefon är 3,875; [vad är din?](https://whatismyviewport.com/)

Min skrivbords-enhets pixeltäthet ändras vid webbläsarzoom, men är som standard 1,5 (min `System > Display > Scale` är trots allt 150%).

Bildfiler (exklusive SVG) avkodas till ett rutnät av pixlar. **Det är irriterande svårt att få bildpixlar att visas perfekt i ett 1:1-förhållande med enhetspixlar - men med `srcset` kan du komma *tillräckligt nära***, och lite Javascript kan justera html-elementens storlek efter laddning om du har verkligen rättfärdigade skäl för att behöva den perfekta mappningen, även om sådana förbjudna konstformer inte kommer att avslöjas här.

> Andra absoluta [enheter (in, pc, pt, mm, cm, Q)](https://developer.mozilla.org/sv/docs/Web/CSS/length) definieras i termer av antal CSS-pixlar och låtsas att allt är 96dpi. Utvecklare undviker absoluta enheter eftersom det oftast är bättre att använda enheter som härleds från teckenstorleken eller vyfältet/behållarens dimensioner. Enhetsskillnader kan förstöra en layout om användaren justerar sin `Accessibility > Text Size` multiplikator, zoomar webbläsaren eller roterar enheten. Självklart bör du göra alla dessa saker innan du lanserar din webbplats.
