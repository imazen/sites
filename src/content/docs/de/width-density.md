---
taskInputHash: ac4afe89e19ac408
title: Breiten- und Dichtebeschreibungen
description: Beispiele zur Verwendung von Breiten- und Dichtebeschreibungen in `srcset`
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---
Verstehen von Breiten- (w) und Dichtebeschreibungen (x) in `srcset`. Verwenden Sie Beispiele und verwenden Sie Markdown.

> `srcset` ist ein HTML-Attribut, das Entwicklern ermöglicht, mehrere Bildquellen mit unterschiedlichen Auflösungen oder Pixeldichten bereitzustellen und dem Browser die Auswahl des passenden Bildes basierend auf den Anzeigeeigenschaften des Geräts zu überlassen. Das `srcset`-Attribut verwendet eine Kombination aus `URL` und `w`- oder `x`-Beschreibungen, um die Bilder anzugeben.
## Breiten- (`w`) Beschreibung

> Die `w`-Beschreibung wird verwendet, um die Breite eines Bildes in Pixeln anzugeben. Sie wird verwendet, wenn wir dem Browser die Abmessungen eines Bildes bereitstellen möchten, damit er das passende Bild für den verfügbaren Bildschirmplatz auswählen kann.

> Die Syntax für die Verwendung der `w`-Beschreibung in `srcset` ist wie folgt:

```html
<img src="small.jpg"
  srcset="small.jpg 500w,
          medium.jpg 1000w,
          large.jpg 2000w"
  alt="Beispielbild">
```



> Im obigen Beispiel haben wir dem Browser drei Bilder und deren jeweilige Breiten in Pixeln bereitgestellt. Der Browser wird das Bild mit der Breite auswählen, die dem verfügbaren Bildschirmplatz am nächsten kommt.
## Dichte- (`x`) Beschreibung

> Die `x`-Beschreibung wird verwendet, um die Pixeldichte eines Bildes anzugeben, das ist das Verhältnis von physischen Pixeln zu CSS-Pixeln. Sie wird verwendet, wenn wir dem Browser verschiedene Versionen desselben Bildes mit unterschiedlichen Pixeldichten bereitstellen möchten.

> Die Syntax für die Verwendung der `x`-Beschreibung in `srcset` ist wie folgt:

```html
<img src="small.jpg"
  srcset="small.jpg 1x,
          medium.jpg 2x,
          large.jpg 3x"
  alt="Beispielbild">
```


> Im obigen Beispiel haben wir dem Browser drei Bilder und deren entsprechende Pixeldichten bereitgestellt. Der Browser wird das Bild mit der Pixeldichte auswählen, die der des Geräts am nächsten kommt.

> Beachten Sie, dass die `w`- und `x`-Beschreibungen gemeinsam im gleichen `srcset`-Attribut verwendet werden können, um dem Browser mehr Auswahlmöglichkeiten zu bieten.
