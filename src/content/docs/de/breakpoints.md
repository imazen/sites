---
taskInputHash: 0c1faec163db5ba7
title: Breakpoints & Bilder
description: Warum einige (aber nicht alle) Breakpoints für Ihre Bilder wichtig sind
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---

### Hintergrund

Kleine Bildschirme und große Monitore benötigen unterschiedliche Layouts. Für `srcset` und `sizes` müssen wir wissen, wann sich das Layout ändert.

Webentwickler müssen entscheiden, was auf kleineren Bildschirmen verkleinert, versteckt oder umplatziert werden soll - oder häufiger, was auf größeren Bildschirmen erweitert, enthüllt oder hinzugefügt werden soll. Sie haben auch sehr wenig Informationen zur Verfügung. Nutzen die User ein Tablet oder ein Telefon im Querformat - oder ein kleines Browserfenster?

Wir müssen eine beliebige Viewport-Breite wählen, bei der sich das Layout ändert. Dies nennt man einen **Breakpoint**. Es ist eine willkürliche Anzahl von CSS-Pixeln ([keine Geräte-Pixel](/de/pixels-not-pixels)). Polypane hat einen [großartigen Artikel](https://polypane.app/blog/the-breakpoints-we-tested-in-2021-and-the-ones-to-test-in-2022/#the-breakpoints-to-develop-on-in-2023) über häufig verwendete Breakpoints.

Einige Bilder (wie Logos oder Icons oder Buttons) könnten unempfindlich gegenüber den durch diese Breakpoints verursachten Layoutänderungen sein (und mit [srcset-Dichtebeschreibungen](/de/density-descriptors) in Ordnung sein).

Hauptinhaltbilder sind durch die Größe ihres Containers begrenzt. Typischerweise wird der Hauptinhaltsbereich einer Seite auf den größten Bildschirmen auf eine bestimmte Breite begrenzt, eine `max-width`, aber auf kleinen Bildschirmen füllt der Hauptinhaltsbereich den gesamten Viewport.

Wenn Sie an einigen Breakpoints mehr als eine Spalte haben, wird es schwieriger, die effektiven Größenregeln zu berechnen, da sich der Prozentsatz der Viewport-Breite, den das Bild einnimmt, ändern wird.

### Die einfache Methode

Abgesehen davon, denken Sie nicht zu viel darüber nach. Sie werden wahrscheinlich mit der folgenden Annäherung sehr gut zurechtkommen:

1. Bei welcher Größe hört die Hauptspalte (oder der Container des Bildes) auf zu wachsen? Bis zu dieser Viewport-Breite können wir `100vw` für das `sizes`-Attribut des Bildes verwenden, um anzugeben, dass das Bild 100% der Viewport-Breite einnimmt.  
2. Was ist die maximale Breite, die dieser Container jemals erreicht? Wir können diese als feste `width` für alles andere festlegen.

Wenn Ihre Antwort auf 1 700px und Ihre Antwort auf 2 800px war, können Sie das folgende `sizes`-Attribut verwenden:

```html
<!-- Dies sind CSS-Pixel, keine Geräte-Pixel oder Bild-Pixel. -->
<img [...] sizes="(max-width: 700px) 100vw, 800px"  />
```

> Man könnte meinen, dass der Browser basierend auf dem CSS all diese Berechnungen leicht für uns erledigen könnte. Leider sind Browser aggressiv bestrebt, eine Bild-URL auszuwählen, *bevor* die Stylesheets heruntergeladen werden. Also müssen wir die Berechnungen selbst durchführen, und es geschieht ihnen recht, wenn wir es nicht perfekt hinbekommen.
