---
taskInputHash: e2762e3192cff2e7
title: FAQ
description: Häufig gestellte Fragen zum Stylen und Anordnen von Bildern mit CSS
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---
Einige häufig gestellte Fragen im Zusammenhang mit dem Stylen und Anordnen von Bildern mit CSS sind:

**1. Wie legt man die Größe eines Bildes in CSS fest?**

Um die Größe eines Bildes in CSS festzulegen, können Sie die Eigenschaften `width` und `height` verwenden. Um beispielsweise die Breite eines Bildes auf 300 Pixel zu setzen, können Sie den folgenden CSS-Code verwenden:

```css
img {
  width: 300px;
}
``` 

**2. Wie zentriert man ein Bild horizontal und vertikal mit CSS?**

Um ein Bild horizontal und vertikal mit CSS zu zentrieren, können Sie die Eigenschaften `display: flex`, `justify-content: center` und `align-items: center` auf einem Container verwenden, der das Bild enthält. Um beispielsweise ein Bild innerhalb eines `div`-Elements zu zentrieren, können Sie den folgenden CSS-Code verwenden:

```css
div {
  display: flex;
  justify-content: center;
  align-items: center;
}

div img {
  /* Optional: maximale Breite für das Bild festlegen */
  max-width: 100%;
}
``` 

**3. Wie macht man ein Bild mit CSS responsiv?**

Um ein Bild mit CSS responsiv zu machen, können Sie die Eigenschaft `max-width: 100%` auf dem Bild verwenden. Dies stellt sicher, dass das Bild nie die Breite seines Containers überschreitet. Zum Beispiel:

```css
img {
  max-width: 100%;
  height: auto;
}
``` 

**4. Wie fügt man einem Bild in CSS einen Rahmen oder Schatten hinzu?**

Um einem Bild in CSS einen Rahmen oder Schatten hinzuzufügen, können Sie die Eigenschaften `border` und `box-shadow` verwenden. Zum Beispiel:

```css
img {
  border: 1px solid black;
  box-shadow: 2px 2px 5px rgba(0, 0, 0, 0.5);
}
``` 

**5. Wie richtet man Bilder nebeneinander mit CSS aus?**

Um Bilder nebeneinander mit CSS auszurichten, können Sie die Eigenschaft `display: inline-block` auf den Bildern verwenden. Zum Beispiel:

```css
img {
  display: inline-block;
  /* Optional: einen Abstand zwischen den Bildern festlegen */
  margin-right: 10px;
}
``` 

**6. Wie legt man ein Hintergrundbild in CSS fest?**

Um ein Hintergrundbild in CSS festzulegen, können Sie die Eigenschaft `background-image` verwenden. Zum Beispiel:

```css
div {
  background-image: url('image.jpg');
}
``` 

**7. Wie schneidet man ein Bild in CSS zu?**

Um ein Bild mit CSS zuzuschneiden, können Sie die Eigenschaft `clip` verwenden. Zum Beispiel:

```css
img {
  clip: rect(0px, 100px, 100px, 0px);
}
```

Dies schneidet das Bild auf ein 100x100 Pixel großes Quadrat, das von der oberen linken Ecke beginnt.

**8. Wie fügt man einem Bild mit CSS einen Hover-Effekt hinzu?**

Um einem Bild mit CSS einen Hover-Effekt hinzuzufügen, können Sie die Pseudo-Klasse `:hover` verwenden. Zum Beispiel:

```css
img {
  /* Den Anfangszustand des Bildes festlegen */
  opacity: 0.8;
}

img:hover {
  /* Den Zustand des Bildes beim Hovering darüber festlegen */
  opacity: 1;
}
``` 

**9. Wie kontrolliert man den Abstand zwischen Bildern mit CSS?**

Um den Abstand zwischen Bildern mit CSS zu kontrollieren, können Sie die Eigenschaft `margin` verwenden. Zum Beispiel:

```css
img {
  margin-right: 10px;
}
```

Dies fügt jedem Bild einen Abstand von 10 Pixeln rechts hinzu.

**10. Wie erstellt man eine Diashow von Bildern mit CSS?**

Um eine Diashow von Bildern mit CSS zu erstellen, können Sie die `@keyframes`-Regel verwenden, um die Animation zu definieren, und die `animation`-Eigenschaft, um sie auf die Bilder anzuwenden. Zum Beispiel:

```css
@keyframes slideshow {
  0% { opacity: 0; }
  100% { opacity: 1; }
}

img {
  /* Den Anfangszustand der Bilder festlegen */
  opacity: 0;
  /* Die Dauer und Timing-Funktion der Animation festlegen */
  animation: slideshow
```
