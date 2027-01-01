---
taskInputHash: a6288be511661d7d
title: px ≠ píxeles
description: Píxeles de dispositivo ≠ píxeles del navegador ≠ píxeles de imagen
sidebar_sort_priority: 900
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: es
---
### Píxeles de dispositivo ≠ px del navegador ≠ px de imagen

Gracias a Apple, los píxeles de CSS y HTML (`px`) **casi siempre se mapean a múltiples píxeles del dispositivo/impresora**. El devicePixelRatio en mi teléfono es 3.875; [¿cuál es el tuyo?](https://whatismyviewport.com/) 

El devicePixelRatio en mi escritorio cambia con el zoom del navegador, pero por defecto es 1.5 (mi `Sistema > Pantalla > Escala` es 150%, después de todo).

Los archivos de imagen (excluyendo SVG) se decodifican en una cuadrícula de píxeles. **Es irritantemente difícil hacer que los píxeles de imagen se muestren perfectamente a una proporción 1:1 con los píxeles del dispositivo - pero con `srcset` puedes acercarte lo suficiente***, y un poco de Javascript puede ajustar el tamaño del elemento html después de la carga si tienes razones realmente justificadas para necesitar ese mapeo perfecto, aunque tales artes prohibidas no serán reveladas aquí.

> Otras [unidades absolutas (in, pc, pt, mm, cm, Q)](https://developer.mozilla.org/es/docs/Web/CSS/length) están definidas en términos de número de píxeles CSS y pretenden que todo sea a 96dpi. Los desarrolladores evitan las unidades absolutas porque generalmente es mejor usar unidades derivadas del tamaño de la fuente o de las dimensiones del viewport/contenedor. Las unidades desajustadas pueden romper un diseño si el usuario ajusta su multiplicador de `Accesibilidad > Tamaño de Texto`, hace zoom en el navegador o rota su dispositivo. No hace falta decir que debes hacer todas estas cosas antes de lanzar tu sitio.
