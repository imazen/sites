---
taskInputHash: d8f41694371ff00f
title: srcset e tag <img> sizes
description: Una Guida Efficiente e Opinata alle Immagini Responsive per il 2023
sidebar_sort_priority: 1000
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: it
---

**Una Guida Efficiente e Opinata alle Immagini per il 2023**

Controlla la barra laterale per un approfondimento. Questa è la guida rapida per aggiornare quei tag `<img>` per gestire i dispositivi moderni in tutte le loro varie dimensioni e densità di pixel. Dovresti [sapere che pixel != pixel](/it/pixels-not-pixels) e che `devicePixelRatio` è più probabile che sia intorno a 3.875 che a 1:1. I telefoni moderni fingono di essere larghi 320-428px per leggibilità (in pixel CSS), ma hanno molti pixel di dispositivo per pixel CSS.

> Se la tua immagine non cambia mai dimensione, indipendentemente da quanto riduci la finestra del browser, dovresti usare un [descrittore di densità](/it/density-descriptors) invece di un altro metodo. Questo è spesso adatto per loghi, icone e pulsanti.

Sai quali sono i tuoi [punti di interruzione](/it/breakpoints)? Avrai bisogno di quei numeri per perfezionare la soluzione qui sotto - e almeno il punto di interruzione della larghezza del viewport dove l'area principale del contenuto smette di crescere.


### Il metodo semplice

```html

<img src = "img.jpg?w=480" 
        srcset="img.jpg?format=webp&w=480 480w, 
                img.jpg?format=webp&w=800 800w, 
                img.jpg?format=webp&w=1200 1200w, 
                img.jpg?format=webp&w=1600 1600w, 
                img.jpg?format=webp&w=2000 2000w"

        sizes="(max-width: 700px) 100vw, 800px" alt="Cane che pedala su una bicicletta" />

<!-- Abbiamo assunto che hai un punto di interruzione a 700px.
      E che sotto quella larghezza del viewport, questa immagine occupa il 100% della larghezza, ma
      quando il viewport è più grande, l'immagine è limitata a 800 pixel CSS -->

<!-- Si presume che tu stia utilizzando un server di immagini compatibile con RIAPI come Imageflow.
     La produzione on-the-fly di varianti di immagine è essenziale per la sanità mentale degli sviluppatori. -->
```
