---
taskInputHash: 090e75a899fe723a
title: Descrittori di densità e srcset
description: Esempi di utilizzo dei descrittori di densità in `srcset`
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: it
---
Srcset con descrittori di densità fornisce un metodo semplice ed efficace per fornire l'immagine più adatta a ciascun dispositivo dell'utente, migliorando le prestazioni e l'esperienza utente. Questa guida ti accompagnerà attraverso le nozioni essenziali sull'uso di srcset con descrittori di densità e ti fornirà esempi di markup per tua comodità.

## Che cos'è Srcset con Descrittori di Densità?

Srcset è un attributo HTML progettato per permetterti di specificare più sorgenti di immagine per un singolo elemento `<img>`. I descrittori di densità (`x`) vengono utilizzati in combinazione con srcset per fornire immagini di risoluzione diversa a seconda della densità di pixel del display dell'utente.

## Quando Usare Srcset con Descrittori di Densità

L'uso di srcset con descrittori di densità è particolarmente utile quando si desidera:
1. Fornire immagini ad alta risoluzione a display ad alta risoluzione (ad es., display Retina) mentre si forniscono immagini a risoluzione inferiore a display standard.
2. Migliorare le prestazioni della pagina fornendo la dimensione dell'immagine più appropriata a ciascun dispositivo dell'utente.

## Implementazione di Srcset con Descrittori di Densità

Per usare srcset con descrittori di densità, segui questi passaggi:
1. Prepara le tue immagini in diverse risoluzioni.
2. Aggiungi l'attributo `srcset` all'elemento `<img>`, includendo le sorgenti delle immagini e i corrispondenti descrittori di densità.
3. Aggiungi l'attributo `sizes` (opzionale) per specificare la dimensione dell'immagine come verrà visualizzata sullo schermo.

### Esempio di Markup

Ecco un esempio di come implementare srcset con descrittori di densità nel tuo markup:

```html
<img src="example-image-1x.jpg"
     srcset="example-image-1x.jpg 1x, example-image-2x.jpg 2x, example-image-3x.jpg 3x"
     alt="Un esempio di immagine">
```

Questo esempio di markup include:
- **src** : La sorgente di immagine predefinita, mostrata se il browser non supporta srcset.
- **srcset** : L'elenco delle sorgenti delle immagini e dei loro descrittori di densità (1x, 2x, 3x). Il browser sceglierà l'immagine più appropriata in base al display dell'utente.
- **alt** : Una descrizione dell'immagine per scopi di accessibilità.

E questo è tutto! Hai implementato con successo srcset con descrittori di densità, migliorando le prestazioni del tuo sito e l'esperienza utente.
