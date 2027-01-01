---
taskInputHash: e65ccc51f2bf22c1
title: Come sceglie il browser
description: Come sceglie il browser tra le immagini elencate nell'attributo srcset
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: it
---
Come sceglie il browser tra le immagini elencate nell'attributo srcset? Ecco un passo-passo, con esempi sia per le specifiche di larghezza che di densità e come il browser decide in base al dispositivo e al viewport.

- Quando si utilizza l'attributo `srcset` in HTML, il browser usa un insieme di regole per scegliere l'immagine più appropriata da un elenco di fonti fornite. Queste regole dipendono sia dalle caratteristiche del display del dispositivo (risoluzione, densità di pixel) sia dalla dimensione del viewport. L'attributo `srcset` consente di specificare immagini diverse in base alla larghezza (usando il descrittore `w`) o alla densità di pixel (usando il descrittore `x`). Vediamo ciascun caso con esempi.

1\. Descrittore di larghezza (`w`):

Supponiamo di avere il seguente attributo `srcset`:

```html

<img src="example-small.jpg" srcset="example-small.jpg 400w, example-medium.jpg 800w, example-large.jpg 1600w" alt="Immagine di esempio">

```

Il browser seguirà questi passaggi:

a. Determinare il DPR (Rapporto Pixel Dispositivo) del dispositivo. Ad esempio, un display standard ha un DPR di 1, mentre un display ad alta risoluzione (Retina) ha un DPR di 2 o superiore.

b. Calcolare la larghezza effettiva per ciascuna immagine nel `srcset`. Moltiplicare il descrittore di larghezza per il DPR. Per un dispositivo con un DPR di 1:

- example-small.jpg: 400 \* 1 = 400px

- example-medium.jpg: 800 \* 1 = 800px

- example-large.jpg: 1600 \* 1 = 1600px

c. Confrontare le larghezze effettive con la larghezza del viewport. Supponiamo che la larghezza del viewport sia 420px. Il browser sceglierà l'immagine più piccola con una larghezza effettiva maggiore o uguale alla larghezza del viewport. In questo caso, selezionerà `example-medium.jpg`.

1\. Descrittore di densità di pixel (`x`):

Supponiamo di avere il seguente attributo `srcset`:

```html

<img src="example-1x.jpg" srcset="example-1x.jpg 1x, example-2x.jpg 2x, example-3x.jpg 3x" alt="Immagine di esempio">

```

Il browser seguirà questi passaggi:

a. Determinare il DPR (Rapporto Pixel Dispositivo) del dispositivo. Ad esempio, un display standard ha un DPR di 1, mentre un display ad alta risoluzione (Retina) ha un DPR di 2 o superiore.

b. Confrontare il DPR del dispositivo con i descrittori `x` nel `srcset`. In questo caso, abbiamo tre immagini con i seguenti descrittori:

- example-1x.jpg: 1x

- example-2x.jpg: 2x

- example-3x.jpg: 3x

c. Scegliere l'immagine con il descrittore `x` che è più vicino al DPR del dispositivo. Per un dispositivo con un DPR di 1, il browser selezionerà `example-1x.jpg`. Per un dispositivo con un DPR di 2, sceglierà `example-2x.jpg`, e così via.

È importante notare che puoi anche utilizzare l'attributo `sizes` in combinazione con l'attributo `srcset` per fornire più informazioni su come l'immagine verrà visualizzata a diverse larghezze di viewport. Questo è particolarmente utile quando si utilizza il descrittore di larghezza (`w`). Ecco un esempio:

```html

<img src="example-small.jpg" srcset="example-small.jpg 400w, example-medium.jpg 800w, example-large.jpg 1600w" sizes="(max-width: 480px) 100vw, (max-width: 960px) 50vw,

```
