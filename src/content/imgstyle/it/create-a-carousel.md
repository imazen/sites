---
taskInputHash: 24abe0ac99c8ad0b
title: >-
  Traduci attentamente anche il titolo e la descrizione dell'articolo; non usare
  & o < o >
   Creare un carosello
description: Come creare un carosello su un sito web
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: it
---
Ecco i passaggi generali per creare un carosello di immagini su un sito web:
1. Crea un nuovo file HTML per il tuo carosello di immagini. Puoi chiamarlo qualcosa come "carousel.html".
2. Aggiungi la struttura HTML al tuo file. Questo include tipicamente la sezione head con un titolo e qualsiasi foglio di stile CSS necessario, e la sezione body dove aggiungerai il carosello vero e proprio.
3. Crea un contenitore per il tuo carosello usando un tag `<div>`. Dagli un ID o una classe così potrai stilizzarlo successivamente.
4. All'interno del contenitore, aggiungi gli elementi immagine individuali usando il tag `<img>`. Puoi impostare l'attributo source al percorso del file immagine o all'URL, e aggiungere qualsiasi testo alt o didascalie se necessario.
5. Aggiungi i pulsanti di navigazione al tuo carosello usando tag `<button>` o `<a>`. Avrai bisogno di un pulsante o collegamento per la freccia sinistra e un altro per la freccia destra.
6. Aggiungi codice JavaScript per rendere funzionale il tuo carosello. Dovrai ascoltare gli eventi di clic sui pulsanti di navigazione e aggiornare la visualizzazione del carosello di conseguenza. Puoi fare questo usando l'API DOM o una libreria JavaScript come jQuery o React.

Ecco un esempio di codice per creare un semplice carosello di immagini usando jQuery:

```html
<!DOCTYPE html>
<html>
<head>
	<title>My Image Carousel</title>
	<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/OwlCarousel2/2.3.4/assets/owl.carousel.min.css">
	<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/OwlCarousel2/2.3.4/assets/owl.theme.default.min.css">
	<style>
		.carousel {
			margin: 50px auto;
		}
		.carousel img {
			width: 100%;
			height: auto;
		}
		.owl-nav {
			position: absolute;
			top: 50%;
			transform: translateY(-50%);
			width: 100%;
		}
		.owl-prev, .owl-next {
			position: absolute;
			top: 0;
			bottom: 0;
			margin: auto;
			width: 50px;
			height: 50px;
			background-color: rgba(0, 0, 0, 0.5);
			color: #fff;
			font-size: 30px;
			text-align: center;
			line-height: 50px;
			cursor: pointer;
			border-radius: 50%;
		}
		.owl-prev {
			left: 0;
		}
		.owl-next {
			right: 0;
		}
	</style>
</head>
<body>
	<div class="carousel owl-carousel owl-theme">
		<img src="image1.jpg" alt="Immagine 1">
		<img src="image2.jpg" alt="Immagine 2">
		<img src="image3.jpg" alt="Immagine 3">
		<img src="image4.jpg" alt="Immagine 4">
		<img src="image5.jpg" alt="Immagine 5">
		<img src="image6.jpg" alt="Immagine 6">
	</div>
	<script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
	<script src="https://cdnjs.cloudflare.com/ajax/libs/OwlCarousel2/2.3.4/owl.carousel.min.js"></script>
	<script>
		$(document).ready(function(){
			$('.carousel').owlCarousel({
				loop:true,
				margin:10,
				nav:true,
				navText: ["<i class='fa fa-angle-left'></i>","<i class='fa fa-angle-right'></i>"],
				responsive:{
					0:{
```
