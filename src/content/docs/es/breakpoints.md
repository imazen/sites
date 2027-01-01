---
taskInputHash: bc576894d95a14f1
title: Puntos de quiebre e imágenes
description: Por qué algunos (pero no todos) puntos de quiebre importan para tus imágenes
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: es
---
### Antecedentes

Las pantallas pequeñas y los monitores grandes necesitan diferentes diseños. Para el propósito de `srcset` y `sizes`, necesitamos saber en qué punto cambia el diseño.

Los desarrolladores web deben decidir qué reducir, ocultar o reubicar en pantallas más pequeñas, o más comúnmente, qué expandir, revelar o agregar en pantallas más grandes. También tienen muy poca información con la cual trabajar. ¿El usuario está en una tableta o en un teléfono en modo horizontal, o en una ventana de navegador pequeña?

Tenemos que elegir un ancho de ventana gráfica arbitrario donde cambie el diseño. Esto se llama un **punto de quiebre**. Es un número arbitrario de píxeles CSS ([no de píxeles de dispositivo](/es/pixels-not-pixels)). Polypane tiene un [excelente artículo](https://polypane.app/blog/the-breakpoints-we-tested-in-2021-and-the-ones-to-test-in-2022/#the-breakpoints-to-develop-on-in-2023) sobre puntos de quiebre comúnmente utilizados.

Algunas imágenes (como logotipos, iconos o botones) pueden ser inmunes a los cambios de diseño causados por estos puntos de quiebre (y estar bien con [descriptores de densidad srcset](/es/density-descriptors)). 

Las imágenes del contenido principal estarán limitadas por el tamaño de su contenedor. Típicamente, el área de contenido principal de una página se limitará a un cierto ancho en las pantallas más grandes, una `max-width`, pero en pantallas pequeñas, el área de contenido principal llenará toda la ventana gráfica.

Si tienes más de una columna en algunos puntos de quiebre, será más difícil calcular las reglas de tamaño efectivas, ya que cambiará el porcentaje del ancho de la ventana gráfica que ocupa la imagen.

### El método fácil

Dicho esto, no lo pienses demasiado. Probablemente estarás muy bien con la siguiente aproximación:

1. ¿A qué tamaño deja de crecer la columna principal (o el contenedor de la imagen)? Hasta ese ancho de ventana gráfica, podemos usar `100vw` para el atributo `sizes` de la imagen para decir que la imagen ocupa el 100% del ancho de la ventana gráfica.  
2. ¿Cuál es el ancho máximo que alcanza ese contenedor? Podemos establecer eso como un `ancho` fijo para todo lo demás. 

Si tu respuesta a 1 fue 700px y tu respuesta a 2 fue 800px, puedes usar el siguiente atributo `sizes`:

```html
<!-- Estos son píxeles CSS, no píxeles de dispositivo o de imagen. -->
<img [...] sizes="(max-width: 700px) 100vw, 800px"  />
```

> Podrías pensar que el navegador podría manejar todos estos cálculos por nosotros basándose en el CSS. Desafortunadamente, los navegadores están muy ansiosos por elegir una URL de imagen *antes* de que las hojas de estilo se descarguen. Así que tenemos que hacer los cálculos nosotros mismos, y les sirve bien si no lo hacemos perfecto.
