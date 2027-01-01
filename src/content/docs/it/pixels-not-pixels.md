---
taskInputHash: 6b714ff9a9f3c89d
title: px ≠ pixel
description: I px del dispositivo ≠ i px del browser ≠ i px dell'immagine
sidebar_sort_priority: 900
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: it
---
### I pixel del dispositivo ≠ i px del browser ≠ i px dell'immagine

Grazie ad Apple, i pixel CSS e HTML (`px`) **quasi sempre corrispondono a pixel multipli del dispositivo/stampante**. Il devicePixelRatio sul mio telefono è 3.875; [qual è il tuo?](https://whatismyviewport.com/)

Il devicePixelRatio del mio desktop cambia con lo zoom del browser, ma per default è 1.5 (il mio `Sistema > Schermo > Scala` è 150%, dopotutto).

I file immagine (esclusi SVG) si decodificano in una griglia di pixel. **È incredibilmente difficile far sì che i pixel dell'immagine si visualizzino perfettamente in un rapporto 1:1 con i pixel del dispositivo - ma con `srcset` puoi arrivare *abbastanza vicino***, e un po' di Javascript può regolare la dimensione dell'elemento html dopo il caricamento se hai veramente giustificati motivi per avere quella mappatura perfetta, anche se queste arti proibite non saranno rivelate qui.

> Altre [unità assolute (in, pc, pt, mm, cm, Q)](https://developer.mozilla.org/it/docs/Web/CSS/length) sono definite in termini di numero di pixel CSS e fingono che tutto sia a 96dpi. Gli sviluppatori evitano le unità assolute perché generalmente è meglio usare unità derivate dalla dimensione del font o dalle dimensioni del viewport/contenitore. Unità non corrispondenti possono rompere un layout se l'utente regola il moltiplicatore `Accessibilità > Dimensione testo`, zooma il browser o ruota il dispositivo. Inutile dire che dovresti fare tutte queste cose prima di lanciare il tuo sito.
