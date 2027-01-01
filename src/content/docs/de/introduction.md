---
taskInputHash: 1ad5038cdea1cbf3
title: srcset & `<img>` Größen
description: Ein effizienter und meinungsstarker Leitfaden zu responsiven Bildern für 2023
sidebar_sort_priority: 1000
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---

**Ein effizienter und meinungsstarker Leitfaden zu Bildern für 2023**

Überprüfen Sie die Seitenleiste für den tiefen Einblick. Dies ist die Schnellreferenz, um die `<img>`-Tags zu aktualisieren, damit sie moderne Geräte in all ihren verschiedenen Größen und Pixeldichten handhaben. Sie sollten [wissen, dass Pixel != Pixel](/de/pixels-not-pixels) und `devicePixelRatio` eher bei 3.875 als bei 1:1 liegt. Moderne Telefone geben vor, 320-428 Pixel breit zu sein (in CSS-Pixeln), um die Lesbarkeit zu erhöhen, besitzen jedoch viele Gerätepixel pro CSS-Pixel.

> Wenn sich die Größe Ihres Bildes niemals ändert, egal wie schmal Sie das Browserfenster machen, sollten Sie stattdessen einen [Dichte-Deskriptor](/de/density-descriptors) verwenden. Dies ist oft für Logos, Symbole und Schaltflächen geeignet.

Kennen Sie Ihre [Breakpoints](/de/breakpoints)? Sie benötigen diese Zahlen, um die Lösung unten fein abzustimmen - mindestens jedoch den Breakpoint der Viewport-Breite, an dem der Hauptinhaltsbereich aufhört zu wachsen.


### Die einfache Methode

```html

<img src = "img.jpg?w=480" 
        srcset="img.jpg?format=webp&w=480 480w, 
                img.jpg?format=webp&w=800 800w, 
                img.jpg?format=webp&w=1200 1200w, 
                img.jpg?format=webp&w=1600 1600w, 
                img.jpg?format=webp&w=2000 2000w"

        sizes="(max-width: 700px) 100vw, 800px" alt="Hund fährt Fahrrad" />

<!-- Wir haben angenommen, dass Sie einen Breakpoint bei 700 Pixeln haben. 
      Und dass unter dieser Viewport-Breite dieses Bild 100% der Breite einnimmt, aber
      wenn der Viewport größer ist, ist das Bild auf 800 CSS-Pixel begrenzt -->

<!-- Dies nimmt an, dass Sie einen RIAPI-konformen Bild-Server wie Imageflow verwenden. 
     Die Produktion von Bildvarianten „on-the-fly“ ist für die Entwickler-Gesundheit unerlässlich. -->
```
