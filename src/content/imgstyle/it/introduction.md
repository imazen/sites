---
taskInputHash: 30c4bfdaee840013
title: Nuove funzionalità CSS per le immagini
description: Nuove funzionalità CSS per le immagini
sidebar_sort_priority: 1000
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: it
---
Il CSS moderno offre agli sviluppatori strumenti concisi ed efficaci per una gestione robusta delle immagini:

- **Aspect Ratio:**  
  La proprietà `aspect-ratio` impone proporzioni fisse, stabilizzando i layout e prevenendo spostamenti imprevisti mentre le immagini si caricano.  
  ```css  
  .container {  
    aspect-ratio: 16/9;  
  }  
  ```

- **Object Fit & Object Position:**  
  Usa `object-fit` (es. `cover`, `contain`) e `object-position` per controllare in modo preciso il ridimensionamento e l'allineamento delle immagini all'interno dei loro contenitori, eliminando ritagli o distorsioni scomodi.  
  ```css  
  img {  
    object-fit: cover;  
    object-position: center;  
  }  
  ```

- **Image-Set per Adattabilità alla Risoluzione:**  
  La funzione `image-set()` offre il cambio di risoluzione per le immagini di sfondo, garantendo una chiarezza ottimale su dispositivi ad alta DPI.  
  ```css  
  .hero {  
    background-image: image-set(url("hero.png") 1x, url("hero@2x.png") 2x);  
  }  
  ```

- **Miglioramenti Aggiuntivi:**  
  `image-rendering` affina gli algoritmi di scalatura per un output nitido (ideale per la pixel art), mentre `filter` abilita effetti visivi dinamici direttamente in CSS.

Queste funzionalità semplificano notevolmente la presentazione delle immagini, riducendo la dipendenza da hack JavaScript e soluzioni complesse, facilitando così in modo significativo i compiti di sviluppo quotidiani.
