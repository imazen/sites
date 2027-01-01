---
taskInputHash: d5beeef1cd58a995
title: Breakpoint e immagini
description: Perché alcuni (ma non tutti) i breakpoint sono importanti per le tue immagini
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: it
---
### Background

Gli schermi piccoli e i grandi monitor necessitano di layout diversi. Per lo scopo di `srcset` e `sizes`, dobbiamo sapere in quale punto il layout cambia.

Gli sviluppatori web devono decidere cosa ridurre, nascondere o ricollocare sugli schermi più piccoli - o più comunemente, cosa espandere, rivelare o aggiungere sugli schermi più grandi. Hanno anche pochissime informazioni su cui basarsi. L'utente sta usando un tablet o un telefono in modalità landscape - o una piccola finestra del browser?

Dobbiamo scegliere una larghezza del viewport arbitraria in cui il layout cambia. Questo si chiama **breakpoint**. È un numero arbitrario di pixel CSS ([non pixel del dispositivo](/it/pixels-not-pixels)). Polypane ha un [ottimo articolo](https://polypane.app/blog/the-breakpoints-we-tested-in-2021-and-the-ones-to-test-in-2022/#the-breakpoints-to-develop-on-in-2023) sui breakpoint comunemente utilizzati.

Alcune immagini (come loghi o icone o pulsanti) potrebbero essere immuni ai cambiamenti di layout causati da questi breakpoint (e andare bene con i [descrittori di densità srcset](/it/density-descriptors)). 

Le immagini del contenuto principale saranno limitate dalla dimensione del loro contenitore. Tipicamente l'area del contenuto principale di una pagina sarà limitata a una certa larghezza sugli schermi più grandi, un `max-width`, ma sugli schermi piccoli, l'area del contenuto principale riempirà l'intero viewport.

Se hai più di una colonna a alcuni breakpoint, sarà più difficile calcolare le regole di dimensionamento efficaci, poiché la percentuale della larghezza del viewport che l'immagine occupa cambierà.

### Il metodo facile

Detto questo, non pensarci troppo. Probabilmente sarai molto ok con la seguente approssimazione:

1. A che dimensione la colonna principale (o il contenitore dell'immagine) smette di crescere? Fino a quella larghezza del viewport, possiamo usare `100vw` per l'attributo `sizes` dell'immagine per dire che l'immagine occupa il 100% della larghezza del viewport.  
2. Qual è la larghezza massima che il contenitore raggiunge mai? Possiamo impostarla come una `width` fissa per tutto il resto.

Se la tua risposta a 1 è stata 700px e la tua risposta a 2 è stata 800px, puoi usare il seguente attributo `sizes`:

```html
<!-- Questi sono pixel CSS, non pixel del dispositivo o pixel dell'immagine. -->
<img [...] sizes="(max-width: 700px) 100vw, 800px"  />
```

> Si potrebbe pensare che il browser potrebbe gestire bene tutti questi calcoli per noi in base al CSS. Sfortunatamente, i browser sono aggressivamente pronti a scegliere un URL dell'immagine *prima* che i fogli di stile siano scaricati. Quindi dobbiamo fare noi i calcoli, ed è giusto che sia così se non li otteniamo perfetti.
