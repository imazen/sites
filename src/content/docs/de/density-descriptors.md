---
taskInputHash: f4b8265cf62f10cc
title: Dichtebeschreibungen und srcset
description: Beispiele zur Verwendung von Dichtebeschreibungen in `srcset`
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---
Srcset mit Dichtebeschreibungen bietet eine einfache und effektive Methode, um jedem Gerät des Benutzers das am besten geeignete Bild bereitzustellen, was die Leistung und das Benutzererlebnis verbessert. Dieser Leitfaden führt Sie durch die Grundlagen der Verwendung von srcset mit Dichtebeschreibungen und bietet Ihnen für Ihre Bequemlichkeit Markup-Beispiele.
## Was ist Srcset mit Dichtebeschreibungen?

Srcset ist ein HTML-Attribut, das es Ihnen ermöglicht, mehrere Bildquellen für ein einzelnes `<img>`-Element anzugeben. Dichtebeschreibungen (`x`) werden in Verbindung mit srcset verwendet, um je nach Pixeldichte des Displays des Benutzers Bilder in verschiedenen Auflösungen bereitzustellen.
## Wann sollte man Srcset mit Dichtebeschreibungen verwenden?

Die Verwendung von srcset mit Dichtebeschreibungen ist besonders nützlich, wenn Sie:
1. Hochauflösende Bilder für High-DPI-Displays (z.B. Retina-Displays) bereitstellen möchten, während Sie niedrigere Auflösungen für Standarddisplays verwenden.
2. Die Seitengeschwindigkeit verbessern möchten, indem Sie jedem Gerät des Benutzers die am besten geeignete Bildgröße liefern.
## Umsetzung von Srcset mit Dichtebeschreibungen

Um srcset mit Dichtebeschreibungen zu verwenden, befolgen Sie diese Schritte:
1. Bereiten Sie Ihre Bilder in verschiedenen Auflösungen vor. 
2. Fügen Sie das `srcset`-Attribut zum `<img>`-Element hinzu, einschließlich der Bildquellen und zugehörigen Dichtebeschreibungen. 
3. Fügen Sie optional das `sizes`-Attribut hinzu, um die Größe des Bildes anzugeben, wie es auf dem Bildschirm angezeigt wird.
### Markup-Beispiel

Hier ist ein Beispiel, wie man srcset mit Dichtebeschreibungen in Ihrem Markup umsetzt:

```html
<img src="example-image-1x.jpg"
     srcset="example-image-1x.jpg 1x, example-image-2x.jpg 2x, example-image-3x.jpg 3x"
     alt="Ein Beispielbild">
```

Dieses Markup-Beispiel umfasst: 
- **src** : Die Standardbildquelle, die angezeigt wird, wenn der Browser srcset nicht unterstützt. 
- **srcset** : Die Liste der Bildquellen und ihrer Dichtebeschreibungen (1x, 2x, 3x). Der Browser wählt das am besten geeignete Bild basierend auf dem Display des Benutzers aus. 
- **alt** : Eine Beschreibung des Bildes für Barrierefreiheitszwecke.

Und das war's! Sie haben erfolgreich srcset mit Dichtebeschreibungen implementiert und damit die Leistung und das Benutzererlebnis Ihrer Website verbessert.
