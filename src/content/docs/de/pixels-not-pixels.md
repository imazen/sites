---
taskInputHash: 6c00196fddfef85c
title: px ≠ Pixel
description: Geräte-Px ≠ Browser-Px ≠ Bild-Px
sidebar_sort_priority: 900
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---
### Gerätepixel ≠ Browser-Px ≠ Bild-Px

Dank Apple, CSS- und HTML-Pixel (`px`) **werden fast immer auf mehrere Geräte-/Drucker-Pixel abgebildet**. Der devicePixelRatio auf meinem Telefon beträgt 3.875; [wie ist Ihrer?](https://whatismyviewport.com/)

Der devicePixelRatio auf meinem Desktop ändert sich bei der Browser-Zoomstufe, ist aber standardmäßig auf 1.5 eingestellt (mein `System > Anzeige > Skalierung` beträgt schließlich 150%).

Bilddateien (außer SVG) werden zu einem Pixelraster decodiert. **Es ist ärgerlich schwierig, Bildpixel perfekt im Verhältnis 1:1 mit Gerätepixeln anzuzeigen - aber mit `srcset` kann man *nahe genug* kommen**, und ein bisschen JavaScript kann die Größe des HTML-Elements nach dem Laden anpassen, wenn Sie wirklich gerechtfertigte Gründe für die perfekte Abbildung haben, obwohl hier solche verbotenen Künste nicht enthüllt werden.

> Andere absolute [Einheiten (in, pc, pt, mm, cm, Q)](https://developer.mozilla.org/de/docs/Web/CSS/length) werden in Anzahl der CSS-Pixel definiert und tun so, als ob alles 96dpi wäre. Entwickler vermeiden absolute Einheiten, da es generell besser ist, Einheiten zu verwenden, die sich aus der Schriftgröße oder den Ansichten-/Container-Dimensionen ableiten. Mismatched-Einheiten können ein Layout zerstören, wenn der Benutzer seinen `Barrierefreiheit > Textgröße`-Multiplikator anpasst, den Browser zoomt oder sein Gerät dreht. Es versteht sich von selbst, dass Sie all diese Dinge tun sollten, bevor Sie Ihre Seite veröffentlichen.
