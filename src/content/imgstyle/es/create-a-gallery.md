---
taskInputHash: dfdb46f5fec4f0f9
title: >-
  También traduce cuidadosamente el título y la descripción para el artículo; no
  uses & ni < ni >
   Crear una galería
description: Cómo crear una galería en un sitio web
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: es
---
Aquí están los pasos generales para crear una galería de imágenes en un sitio web:
1. Crea un nuevo archivo HTML para tu galería de imágenes. Puedes llamarlo algo como "gallery.html".
2. Agrega la estructura HTML a tu archivo. Esto suele incluir la sección de encabezado con un título y cualquier hoja de estilos CSS necesaria, y la sección del cuerpo donde añadirás la galería real.
3. Crea un contenedor para tu galería usando una etiqueta `<div>`. Dale un ID o una clase para que puedas estilizarlo más tarde.
4. Dentro del contenedor, añade elementos individuales de imagen usando la etiqueta `<img>`. Puedes establecer el atributo source al camino del archivo de imagen o URL, y añadir cualquier texto alternativo o leyendas según sea necesario.
5. Estiliza tu galería con CSS. Puedes usar propiedades como display, width, height, margin, padding y border para controlar la disposición y apariencia de tu galería.

Aquí hay un ejemplo de código para crear una galería de imágenes simple:

```html
<!DOCTYPE html>
<html>
<head>
	<title>Mi Galería de Imágenes</title>
	<style>
		.gallery {
			display: flex;
			flex-wrap: wrap;
			justify-content: center;
		}
		.gallery img {
			width: 300px;
			height: 200px;
			margin: 10px;
			object-fit: cover;
			border: 2px solid black;
		}
	</style>
</head>
<body>
	<div class="gallery">
		<img src="image1.jpg" alt="Imagen 1">
		<img src="image2.jpg" alt="Imagen 2">
		<img src="image3.jpg" alt="Imagen 3">
		<img src="image4.jpg" alt="Imagen 4">
		<img src="image5.jpg" alt="Imagen 5">
		<img src="image6.jpg" alt="Imagen 6">
	</div>
</body>
</html>
```

En este ejemplo, el contenedor de la galería tiene una clase "gallery" y se estiliza usando flexbox para organizar las imágenes en una cuadrícula. Cada imagen tiene un ancho de 300px, una altura de 200px, un margen de 10px y un borde de 2px sólido negro. La propiedad object-fit se usa para asegurarse de que las imágenes mantengan su proporción de aspecto incluso si no son del mismo tamaño.

Puedes personalizar este código para ajustarlo a tus necesidades específicas y preferencias de diseño.
