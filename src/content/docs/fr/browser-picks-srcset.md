---
taskInputHash: 3e1e76527f977146
title: Comment le navigateur choisit
description: Comment le navigateur choisit entre les images listées dans l'attribut srcset
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: fr
---
Comment le navigateur choisit-il entre les images listées dans l'attribut srcset ? Voici une étape par étape, avec des exemples pour les spécifications de largeur et de densité et comment le navigateur décide en fonction de l'appareil et de la fenêtre d'affichage.

- Lors de l'utilisation de l'attribut `srcset` en HTML, le navigateur utilise un ensemble de règles pour choisir l'image la plus appropriée à partir d'une liste de sources fournies. Ces règles dépendent à la fois des caractéristiques d'affichage de l'appareil (résolution, densité de pixels) et de la taille de la fenêtre d'affichage. L'attribut `srcset` vous permet de spécifier différentes images en fonction de la largeur (en utilisant le descripteur `w`) ou de la densité de pixels (en utilisant le descripteur `x`). Passons en revue chaque cas avec des exemples.

1\. Descripteur de largeur (`w`) :

Supposons que nous avons l'attribut `srcset` suivant :

```html

<img src="example-small.jpg" srcset="example-small.jpg 400w, example-medium.jpg 800w, example-large.jpg 1600w" alt="Image d'exemple">

```

Le navigateur suivra ces étapes :

a. Déterminer le DPR (Device Pixel Ratio) de l'appareil. Par exemple, un écran standard a un DPR de 1, tandis qu'un écran haute résolution (Retina) a un DPR de 2 ou plus.

b. Calculer la largeur effective pour chaque image dans le `srcset`. Multiplier le descripteur de largeur par le DPR. Pour un appareil avec un DPR de 1 :

- example-small.jpg : 400 \* 1 = 400px

- example-medium.jpg : 800 \* 1 = 800px

- example-large.jpg : 1600 \* 1 = 1600px

c. Comparer les largeurs effectives avec la largeur de la fenêtre d'affichage. Supposons que la largeur de la fenêtre d'affichage est de 420px. Le navigateur choisira la plus petite image ayant une largeur effective supérieure ou égale à la largeur de la fenêtre d'affichage. Dans ce cas, il sélectionnera `example-medium.jpg`.

1\. Descripteur de densité de pixels (`x`) :

Supposons que nous avons l'attribut `srcset` suivant :

```html

<img src="example-1x.jpg" srcset="example-1x.jpg 1x, example-2x.jpg 2x, example-3x.jpg 3x" alt="Image d'exemple">

```

Le navigateur suivra ces étapes :

a. Déterminer le DPR (Device Pixel Ratio) de l'appareil. Par exemple, un écran standard a un DPR de 1, tandis qu'un écran haute résolution (Retina) a un DPR de 2 ou plus.

b. Comparer le DPR de l'appareil avec les descripteurs `x` dans le `srcset`. Dans ce cas, nous avons trois images avec les descripteurs suivants :

- example-1x.jpg : 1x

- example-2x.jpg : 2x

- example-3x.jpg : 3x

c. Choisir l'image avec le descripteur `x` qui est le plus proche du DPR de l'appareil. Pour un appareil avec un DPR de 1, le navigateur sélectionnera `example-1x.jpg`. Pour un appareil avec un DPR de 2, il choisira `example-2x.jpg`, et ainsi de suite.

Il est important de noter que vous pouvez également utiliser l'attribut `sizes` en combinaison avec l'attribut `srcset` pour fournir plus d'informations sur la manière dont l'image sera affichée à différentes largeurs de fenêtre d'affichage. Cela est particulièrement utile lorsqu'on utilise le descripteur de largeur (`w`). Voici un exemple :

```html

<img src="example-small.jpg" srcset="example-small.jpg 400w, example-medium.jpg 800w, example-large.jpg 1600w" sizes="(max-width: 480px) 100vw, (max-width: 960px) 50vw,

```
