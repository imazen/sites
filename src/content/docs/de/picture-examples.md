---
taskInputHash: e73a025d85dd88fc
title: Beispiele zur Verwendung des `<picture>`-Elements
description: >-
  Bietet Beispiele zur Verwendung des `<picture>`-Elements für responsive
  Bilder, Kunstgestaltung und verschiedene Bildformate
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---
Hier sind einige Beispiele für die Verwendung des `<picture>`-Elements und deren Erklärungen:

1\. Beispiel für responsive Bilder:

```html
<picture>
  <source srcset="image-large.jpg" media="(min-width: 768px)" />
  <source srcset="image-medium.jpg" media="(min-width: 480px)" />
  <img src="image-small.jpg" alt="Ein Bild" />
</picture>
```

Erklärung: In diesem Beispiel wird das `<picture>`-Element verwendet, um für verschiedene Bildschirmgrößen unterschiedliche Bildquellen bereitzustellen. Die `<source>`-Elemente geben die verschiedenen Bildquellen mit dem Attribut "srcset" und dem Attribut "media" an, um die Bedingungen zu spezifizieren, unter denen jede Quelle verwendet werden soll. Das `<img>`-Element wird als Fallback für ältere Browser verwendet oder wenn die in den `<source>`-Elementen angegebenen Bedingungen nicht erfüllt sind.

2\. Beispiel für Kunstgestaltung:

```html
<picture>
  <source srcset="image-wide.jpg" media="(orientation: landscape)" />

  <img src="image-portrait.jpg" alt="Ein Bild" />
</picture>
```

Erklärung: In diesem Beispiel wird das `<picture>`-Element verwendet, um je nach Ausrichtung des Geräts unterschiedliche Bildquellen bereitzustellen. Das `<source>`-Element mit dem Attribut "media" auf "(orientation: landscape)" gesetzt, spezifiziert eine Bildquelle für breite Bildschirme, während das `<img>`-Element eine Bildquelle für Hochformatscreens angibt.

3\. Beispiel für unterschiedliche Bildformate:

```html
<picture>
  <source srcset="image.webp" type="image/webp" />

  <source srcset="image.png" type="image/png" />

  <img src="image.jpg" alt="Ein Bild" />
</picture>
```

Erklärung: In diesem Beispiel wird das `<picture>`-Element verwendet, um je nach Bildformat unterschiedliche Bildquellen bereitzustellen. Die `<source>`-Elemente geben mit dem Attribut "srcset" und dem Attribut "type" verschiedene Bildquellen an, um das Bildformat zu spezifizieren. Das `<img>`-Element wird als Fallback für ältere Browser verwendet, die das `<picture>`-Element nicht unterstützen.

## Breakpoints

Im Responsive Design werden Breakpoints genutzt, um zu definieren, wann das Layout einer Website oder Anwendung sich basierend auf der Größe des Viewports ändern soll. Breakpoints werden typischerweise mithilfe von Media Queries in CSS definiert, die je nach Bildschirmbreite unterschiedliche Styles anwenden. Diese Breakpoints können in Verbindung mit dem `<picture>`-Element verwendet werden, um für verschiedene Bildschirmgrößen unterschiedliche Bildquellen bereitzustellen.

Zum Beispiel haben wir im ersten obigen Beispiel das Attribut `media` verwendet, um die Bildschirmbreite anzugeben, unter der jede Quelle verwendet werden soll. Wenn die Bildschirmbreite 768 Pixel oder mehr beträgt, wird die Quelle `image-large.jpg` verwendet; wenn die Bildschirmbreite 480 Pixel oder mehr, aber weniger als 768 Pixel beträgt, wird die Quelle `image-medium.jpg` verwendet; und wenn die Bildschirmbreite weniger als 480 Pixel beträgt, wird die Quelle `image-small.jpg` verwendet. Dies ermöglicht es uns, für jedes Gerät angemessen große Bilder bereitzustellen, wodurch die Ladezeiten der Seite reduziert und die Benutzererfahrung verbessert werden.

Breakpoints können bei jeder Bildschirmgröße definiert werden, und mehrere Breakpoints können verwendet werden, um Layouts zu erstellen, die auf eine breite Palette von Geräten reagieren. Durch die Kombination von Breakpoints mit dem `<picture>`-Element können Sie flexible und responsive Designs erstellen, die auf jedem Gerät großartig aussehen.
