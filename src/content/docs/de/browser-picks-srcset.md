---
taskInputHash: 5550cedb50a40eaf
title: Wie der Browser auswählt
description: Wie der Browser zwischen Bildern im `srcset`-Attribut auswählt
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---
Wie wählt der Browser zwischen den im `srcset`-Attribut aufgeführten Bildern? Hier ist eine Schritt-für-Schritt-Erklärung mit Beispielen für sowohl Breiten- als auch Dichteangaben und wie der Browser basierend auf Gerät und Ansicht entscheidet.

- Bei der Verwendung des `srcset`-Attributs in HTML nutzt der Browser eine Reihe von Regeln, um das passendste Bild aus einer Liste bereitgestellter Quellen auszuwählen. Diese Regeln hängen sowohl von den Anzeigeeigenschaften des Geräts (Auflösung, Pixeldichte) als auch von der Ansichtsgröße ab. Das `srcset`-Attribut ermöglicht es, verschiedene Bilder basierend auf der Breite (mit dem `w`-Deskriptor) oder der Pixeldichte (mit dem `x`-Deskriptor) zu spezifizieren. Lassen Sie uns jeden Fall mit Beispielen durchgehen.

1\. Breiten-Deskriptor (`w`):

Angenommen, wir haben das folgende `srcset`-Attribut:

```html

<img src="example-small.jpg" srcset="example-small.jpg 400w, example-medium.jpg 800w, example-large.jpg 1600w" alt="Beispielbild">

```

Der Browser wird diese Schritte befolgen:

a. Bestimmen Sie den DPR (Device Pixel Ratio) des Geräts. Beispielsweise hat ein Standardbildschirm einen DPR von 1, während ein hochauflösender (Retina) Bildschirm einen DPR von 2 oder höher hat.

b. Berechnen Sie die effektive Breite für jedes Bild im `srcset`. Multiplizieren Sie den Breiten-Deskriptor mit dem DPR. Für ein Gerät mit einem DPR von 1:

- example-small.jpg: 400 \* 1 = 400px

- example-medium.jpg: 800 \* 1 = 800px

- example-large.jpg: 1600 \* 1 = 1600px

c. Vergleichen Sie die effektiven Breiten mit der Ansichtsbreite. Nehmen wir an, die Ansichtsbreite beträgt 420px. Der Browser wählt das kleinste Bild mit einer effektiven Breite, die größer oder gleich der Ansichtsbreite ist. In diesem Fall wird `example-medium.jpg` ausgewählt.

1\. Pixeldichte-Deskriptor (`x`):

Angenommen, wir haben das folgende `srcset`-Attribut:

```html

<img src="example-1x.jpg" srcset="example-1x.jpg 1x, example-2x.jpg 2x, example-3x.jpg 3x" alt="Beispielbild">

```

Der Browser wird diese Schritte befolgen:

a. Bestimmen Sie den DPR (Device Pixel Ratio) des Geräts. Beispielsweise hat ein Standardbildschirm einen DPR von 1, während ein hochauflösender (Retina) Bildschirm einen DPR von 2 oder höher hat.

b. Vergleichen Sie den DPR des Geräts mit den `x`-Deskriptoren im `srcset`. In diesem Fall haben wir drei Bilder mit den folgenden Deskriptoren:

- example-1x.jpg: 1x

- example-2x.jpg: 2x

- example-3x.jpg: 3x

c. Wählen Sie das Bild mit dem `x`-Deskriptor, das dem DPR des Geräts am nächsten kommt. Für ein Gerät mit einem DPR von 1 wird der Browser `example-1x.jpg` auswählen. Für ein Gerät mit einem DPR von 2 wird er `example-2x.jpg` wählen, und so weiter.

Es ist wichtig zu beachten, dass Sie das `sizes`-Attribut in Kombination mit dem `srcset`-Attribut verwenden können, um mehr Informationen darüber bereitzustellen, wie das Bild bei verschiedenen Ansichtsbreiten angezeigt wird. Dies ist besonders nützlich, wenn Sie den Breiten-Deskriptor (`w`) verwenden. Hier ist ein Beispiel:

```html

<img src="example-small.jpg" srcset="example-small.jpg 400w, example-medium.jpg 800w, example-large.jpg 1600w" sizes="(max-width: 480px) 100vw, (max-width: 960px) 50vw,

```
