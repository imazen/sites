---
taskInputHash: 4399d2fb03f3a1b1
title: Fullständig CSS-referens
description: 'Fullständig CSS-referens för effekter, med exempel'
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: sv
---
Här är en omfattande referens för CSS-effekter och ramar som du kan tillämpa på bilder, tillsammans med exempel för var och en:

1. **Ram:** Lägger till en ram runt bilden.

```css
img {
  border: 2px solid black; /* Lägg till en svart ram */
}
```

2. **Skugga:** Lägger till en skugga runt bilden.

```css
img {
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.5); /* Lägg till en skugga */
}
```

3. **Opacitet:** Justerar bildens transparens.

```css
img {
  opacity: 0.5; /* Sätt opaciteten till 50% */
}
```

4. **Gråskala:** Konverterar bilden till gråskala.

```css
img {
  filter: grayscale(100%); /* Gör bilden gråskalig */
}
```

5. **Sepia:** Applicerar en sepiaeffekt på bilden.

```css
img {
  filter: sepia(100%); /* Lägg till en sepia-effekt */
}
```

6. **Suddighet:** Suddar bilden.

```css
img {
  filter: blur(5px); /* Suddar bilden med 5 pixlar */
}
```

7. **Ljusstyrka:** Justerar bildens ljusstyrka.

```css
img {
  filter: brightness(50%); /* Justerar ljusstyrkan till 50% */
}
```

8. **Kontrast:** Justerar bildens kontrast.

```css
img {
  filter: contrast(200%); /* Justerar kontrasten till 200% */
}
```

9. **Tonrotation:** Rotera färgtonen för bilden.

```css
img {
  filter: hue-rotate(90deg); /* Rotera färgtonen med 90 grader */
}
```

10. **Invertera:** Inverterar bildens färger.

```css
img {
  filter: invert(100%); /* Invertera färgerna */
}
```

11. **Mättnad:** Justerar mättnaden för bilden.

```css
img {
  filter: saturate(200%); /* Justerar mättnaden till 200% */
}
```

12. **Sepia:** Applicerar en sepiaeffekt på bilden.

```css
img {
  filter: sepia(100%); /* Lägg till en sepia-effekt */
}
```

13. **Skugga med kant:** Lägger till en skugga med kant till bilden.

```css
img {
  filter: drop-shadow(2px 2px 5px rgba(0, 0, 0, 0.5)); /* Lägg till en skugga med kant */
}
```

14. **Övergång:** Lägger till en övergångseffekt till bilden.

```css
img {
  transition: transform 0.3s ease; /* Lägg till en mjuk övergång vid transformering */
}
img:hover {
  transform: scale(1.1); /* Förstorar bilden vid hovring */
}
```

15. **Animation:** Lägger till en animationseffekt till bilden.

```css
@keyframes slidein {
  from {
    transform: translateX(100%); /* Börja från höger */
  }
  to {
    transform: translateX(0); /* Flytta till ursprungliga positionen */
  }
}
img {
  animation: slidein 1s ease; /* Applicera slide-in animationen */
}
```

Detta är bara några exempel på de många CSS-effekter och ramar du kan tillämpa på bilder. Experimentera med olika stilar för att skapa unika och iögonfallande designer!
