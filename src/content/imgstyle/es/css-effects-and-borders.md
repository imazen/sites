---
taskInputHash: '6248257438e75787'
title: Efectos y bordes CSS
description: Cómo agregar efectos y bordes CSS a una imagen
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: es
---
Para agregar efectos CSS y bordes a una imagen, puedes seguir los siguientes pasos: 
1. Selecciona el elemento de imagen en tu código HTML. Puedes hacerlo utilizando un selector de ID o clase, o seleccionando directamente el elemento `<img>`. 
2. Define un selector de clase o ID en CSS que aplique los estilos deseados a la imagen. Por ejemplo, podrías usar el siguiente código para crear un borde simple alrededor de la imagen:

```css
.my-image {
  border: 2px solid black;
}
```

3. Aplica el selector de clase o ID al elemento de imagen. Por ejemplo, si utilizaste el selector `.my-image` en el paso 2, podrías agregar el siguiente código a tu HTML para aplicar los estilos a la imagen:

```html
<img src="path/to/image.jpg" class="my-image">
```


4. Personaliza los estilos según lo desees. Además de bordes, puedes aplicar una amplia gama de efectos CSS a las imágenes, como filtros, opacidad, transiciones y animaciones. Aquí hay algunos ejemplos de código CSS que pueden usarse para agregar efectos a las imágenes:

```css
/* Agregar un efecto de sombra */
.my-image {
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.5);
}

/* Agregar un efecto de filtro en escala de grises */
.my-image {
  filter: grayscale(100%);
}

/* Agregar un efecto de transición de zoom al pasar el cursor */
.my-image {
  transition: transform 0.3s ease;
}
.my-image:hover {
  transform: scale(1.1);
}
```

Estos son solo algunos ejemplos de los muchos efectos CSS y bordes que puedes usar para mejorar tus imágenes. Experimenta con diferentes estilos para encontrar aquellos que funcionen mejor para tu diseño.
