---
taskInputHash: 1fbed67d74cb992a
title: Ein Bild unterfüttern
description: >-
  Wie man ein Bild zentriert unterfüttert, indem man CSS und das
  Seitenverhältnis verwendet
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: de
---
So können Sie CSS und das Seitenverhältnis verwenden, um ein Bild zu zentrieren und zu unterfüttern: 
1. Zuerst müssen Sie Ihr Bild in ein Containerelement einbetten, z.B. ein `<div>` oder `<figure>`. Dadurch können Sie Stile auf den Container anwenden, die das Bild im Inneren beeinflussen. 
2. Setzen Sie die `position`-Eigenschaft des Containers auf `relative`. Dadurch können Sie das Bild innerhalb des Containers positionieren. 
3. Fügen Sie dem Container ein `::after`-Pseudoelement hinzu. Dies wird verwendet, um das Seitenverhältnis des Bildes beizubehalten und die Unterfütterung zu erstellen. 
4. Setzen Sie die `content`-Eigenschaft des `::after`-Pseudoelements auf einen leeren String. Dies ist notwendig, um das Element zu erstellen. 
5. Setzen Sie die `padding-bottom`-Eigenschaft des `::after`-Pseudoelements auf einen Prozentwert, der dem Seitenverhältnis des Bildes entspricht. Wenn Ihr Bild beispielsweise ein Seitenverhältnis von 4:3 hat, würden Sie das Padding auf `75%` setzen (da 3/4 = 0.75). Dadurch wird das Padding unterhalb des Bildes erstellt. 
6. Setzen Sie die `position`-Eigenschaft des `::after`-Pseudoelements auf `absolute`. Dadurch wird das Element innerhalb des Containers positioniert. 
7. Setzen Sie die Eigenschaften `top`, `left`, `bottom` und `right` des `::after`-Pseudoelements auf `0`. Dadurch wird das Element den Container ausfüllen und das Padding erstellt. 
8. Schließlich setzen Sie die `position`-Eigenschaft des Bildes selbst auf `absolute`. Dadurch können Sie das Bild innerhalb des Containers mit den Eigenschaften `top`, `left`, `bottom` und `right` zentrieren.

Hier ist ein Beispiel für den CSS-Code, den Sie verwenden würden, um ein Bild mit einem Seitenverhältnis von 4:3 zu zentrieren und zu unterfüttern:

```css
.container {
  position: relative;
  width: 100%;
}

.container::after {
  content: "";
  display: block;
  padding-bottom: 75%; /* 4:3 Seitenverhältnis */
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
}

img {
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
  margin: auto;
  max-width: 100%;
  max-height: 100%;
}
```

In diesem Beispiel ist das `.container`-Element der Container für das Bild. Das `::after`-Pseudoelement wird verwendet, um das Padding zu erstellen und das Seitenverhältnis des Bildes beizubehalten. Das `img`-Element ist auf `position: absolute` gesetzt, sodass es innerhalb des Containers mit den Eigenschaften `top`, `left`, `bottom` und `right` zentriert werden kann.

Wenn Sie die `max-width`- und `max-height`-Eigenschaften des Bildes auf `100%` setzen, wird das Bild skaliert, um in den verfügbaren Raum zu passen, während sein Seitenverhältnis beibehalten wird. Das bedeutet, dass das durch das `::after`-Pseudoelement erstellte Padding immer proportional zur Größe des Bildes ist.
