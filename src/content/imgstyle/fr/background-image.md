---
taskInputHash: b13186eef6b9f58c
title: CSS Moderne pour Images de Fond
description: Solutions modernes pour des images de fond réactives en 2024
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: fr
---
Besoin d'une image héro réactive qui fonctionne partout ?

```css
.hero {
  aspect-ratio: 21/9;
  background-image: image-set(
    url("https://i.zr.io/ri/i/sahara.jpg?w=1200") 1x,
    url("https://i.zr.io/ri/i/sahara.jpg?w=2400") 2x
  );
  background-position: center;
  background-size: cover;
}
```

C'est la base. Besoin de plus ? Voici vos scénarios courants :

### Différentes Images pour Mobile/Desktop
```css
.hero {
  aspect-ratio: 1/1;
  background-image: url("https://i.zr.io/ri/i/woman.jpg?w=800&mode=crop&width=1&height=1");
}

@media (min-width: 768px) {
  .hero {
    aspect-ratio: 21/9;
    background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  }
}
```

### Superposition de Texte sur l'Image
```css
.hero {
  aspect-ratio: 21/9;
  background-image: linear-gradient(
      rgba(0, 0, 0, 0.5),
      rgba(0, 0, 0, 0.5)
    ),
    url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  background-size: cover;
  color: white;
  display: grid;
  place-items: center;
}
```

### Fond Plein Écran
```css
.fullscreen-bg {
  background-image: url("https://i.zr.io/ri/i/santorini.jpg?w=1200");
  background-size: cover;
  background-attachment: fixed;
  min-height: 100vh;
}
```

## Fonctionnalités Modernes à Connaître

### image-set() pour le Changement de Résolution
```css
.hero {
  /* Solution de repli pour les anciens navigateurs */
  background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  /* Navigateurs modernes */
  background-image: image-set(
    url("https://i.zr.io/ri/i/sahara.jpg?w=1200") 1x,
    url("https://i.zr.io/ri/i/sahara.jpg?w=2400") 2x
  );
}
```

### aspect-ratio pour un Chargement Stable
```css
.hero {
  aspect-ratio: 21/9;
  background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  background-size: cover;
}
```

### Contenir les Requêtes pour un Design Basé sur Composants
```css
.card {
  container-type: inline-size;
}

@container (min-width: 400px) {
  .card-bg {
    background-image: url("https://i.zr.io/ri/i/pearl-tower.jpg?w=800");
  }
}
```

## Conseils de Performance

1. **Dimensionner correctement**: Adapter les dimensions de l'image à la taille du conteneur
   ```css
   /* Pour un conteneur large de 800px */
   .hero {
     background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=800");
   }
   ```

2. **Utiliser WebP avec une Solution de Repli**
   ```css
   .hero {
     background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200&format=webp");
   }
   ```

3. **Chargement Paresseux avec Intersection Observer**
   ```javascript
   const lazyBackgrounds = document.querySelectorAll('.lazy-background');
   
   const observer = new IntersectionObserver((entries) => {
     entries.forEach(entry => {
       if (entry.isIntersecting) {
         entry.target.style.backgroundImage = entry.target.dataset.background;
         observer.unobserve(entry.target);
       }
     });
   });
   
   lazyBackgrounds.forEach(bg => observer.observe(bg));
   ```

   ```css
   .lazy-background {
     background-image: none;
     background-color: #f0f0f0; /* Couleur de remplacement */
   }
   ```

## Motifs Courants

### Effet Parallaxe (Sans JavaScript)
```css
.parallax {
  background-image: url("https://i.zr.io/ri/i/glacier.jpg?w=1200");
  background-attachment: fixed;
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
  height: 500px;
}
```

### Effet Ken Burns
```css
.ken-burns {
  background-image: url("https://i.zr.io/ri/i/komodo-island.jpg?w=1200");
  background-size: cover;
  animation: kenburns 20s infinite;
}

@keyframes kenburns {
  0% {
    background-size: 100%;
  }
  50% {
    background-size: 120%;
  }
  100% {
    background-size: 100%;
  }
}
```

### Protection de Texte par Superposition de Dégradé
```css
.text-protection {
  background-image: linear-gradient(
      to bottom,
      transparent,
      rgba(0, 0, 0, 0.7)
    ),
    url("https://i.zr.io/ri/i/lake-town.jpg?w=1200");
  background-size: cover;
  color: white;
}
```

## Support des Navigateurs (2024)

- `image-set()`: Support global de 95%+
- `aspect-ratio`: Support global de 95%+
- Requêtes de conteneurs: Support global de 89%+
- `background-size: cover`: Support global de 98%+

Pour une compatibilité plus large, fournissez toujours une image de fond de base avant toute syntaxe moderne.

Rappelez-vous : les images de fond sont décoratives. Si l'image contient un contenu significatif, utilisez plutôt une balise `<img>` pour une meilleure accessibilité et SEO.
