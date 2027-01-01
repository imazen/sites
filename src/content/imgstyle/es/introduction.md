---
taskInputHash: '4962894e20344380'
title: Nuevas características de CSS para imágenes
description: Nuevas características de CSS para imágenes
sidebar_sort_priority: 1000
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: es
---
El CSS moderno ofrece a los desarrolladores herramientas concisas y efectivas para manejar imágenes de manera robusta:

- **Proporción de Aspecto:**  
  La propiedad `aspect-ratio` aplica proporciones fijas, estabilizando los diseños al evitar cambios inesperados mientras las imágenes se cargan.  
  ```css  
  .container {  
    aspect-ratio: 16/9;  
  }  
  ```

- **Ajuste y Posicionamiento de Objetos:**  
  Usa `object-fit` (por ejemplo, `cover`, `contain`) y `object-position` para controlar con precisión el escalado y alineamiento de imágenes dentro de sus contenedores, eliminando recortes o distorsiones incómodas.  
  ```css  
  img {  
    object-fit: cover;  
    object-position: center;  
  }  
  ```

- **Image-Set para Adaptabilidad de Resolución:**  
  La función `image-set()` ofrece la conmutación de resolución para imágenes de fondo, asegurando una claridad óptima en dispositivos de alta resolución.  
  ```css  
  .hero {  
    background-image: image-set(url("hero.png") 1x, url("hero@2x.png") 2x);  
  }  
  ```

- **Mejoras Adicionales:**  
  `image-rendering` ajusta algoritmos de escalado para obtener resultados nítidos (ideal para arte de píxeles), mientras que `filter` permite efectos visuales dinámicos directamente en CSS.

Estas características simplifican significativamente la presentación de imágenes, reduciendo la dependencia de trucos de JavaScript y soluciones complejas, facilitando así notablemente las tareas de desarrollo diario.
