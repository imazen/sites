---
taskInputHash: 7014b7806e0df4e7
title: Añadir relleno a una imagen
description: >-
  Cómo añadir relleno a una imagen usando CSS y la relación de aspecto para
  centrarla
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: es
---
Aquí tienes cómo puedes usar CSS y la relación de aspecto para centrar y añadir relleno a una imagen: 
1. Primero, necesitas envolver tu imagen en un elemento contenedor, como un `<div>` o `<figure>`. Esto te permitirá aplicar estilos al contenedor que afectarán a la imagen dentro. 
2. Configura la propiedad `position` del contenedor a `relative`. Esto te permitirá posicionar la imagen dentro del contenedor. 
3. Añade un pseudo-elemento `::after` al contenedor. Esto se usará para mantener la relación de aspecto de la imagen y crear el relleno. 
4. Configura la propiedad `content` del pseudo-elemento `::after` a una cadena vacía. Esto es necesario para crear el elemento. 
5. Configura la propiedad `padding-bottom` del pseudo-elemento `::after` a un valor porcentual que corresponda a la relación de aspecto de la imagen. Por ejemplo, si tu imagen tiene una relación de aspecto de 4:3, deberías establecer el relleno en `75%` (ya que 3/4 = 0.75). Esto creará el relleno debajo de la imagen. 
6. Configura la propiedad `position` del pseudo-elemento `::after` a `absolute`. Esto posicionará el elemento dentro del contenedor. 
7. Configura las propiedades `top`, `left`, `bottom` y `right` del pseudo-elemento `::after` a `0`. Esto hará que el elemento llene el contenedor, creando el relleno. 
8. Finalmente, configura la propiedad `position` de la imagen a `absolute`. Esto te permitirá centrar la imagen dentro del contenedor usando las propiedades `top`, `left`, `bottom` y `right`.

Aquí tienes un ejemplo del código CSS que usarías para centrar y añadir relleno a una imagen con una relación de aspecto de 4:3:

```css
.container {
  position: relative;
  width: 100%;
}

.container::after {
  content: "";
  display: block;
  padding-bottom: 75%; /* relación de aspecto 4:3 */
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

En este ejemplo, el elemento `.container` es el contenedor para la imagen. El pseudo-elemento `::after` se usa para crear el relleno y mantener la relación de aspecto de la imagen. El elemento `img` está configurado con `position: absolute` para que pueda ser centrado dentro del contenedor usando las propiedades `top`, `left`, `bottom` y `right`.

Al configurar las propiedades `max-width` y `max-height` de la imagen a `100%`, la imagen se escalará para ajustarse al espacio disponible mientras mantiene su relación de aspecto. Esto significa que el relleno creado por el pseudo-elemento `::after` siempre será proporcional al tamaño de la imagen.
