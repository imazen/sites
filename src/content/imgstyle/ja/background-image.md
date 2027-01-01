---
taskInputHash: ab64bbc5fdc3f9cc
title: モダンな背景画像CSS
description: 2024年のレスポンシブ背景画像のためのモダンな解決策
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: ja
---
どこでも機能するレスポンシブなヒーローイメージが必要ですか？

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

これは基本です。さらに必要ですか？こちらが一般的なシナリオです：

### モバイル/デスクトップ用の異なる画像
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

### 画像へのオーバレイテキスト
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

### フルスクリーン背景
```css
.fullscreen-bg {
  background-image: url("https://i.zr.io/ri/i/santorini.jpg?w=1200");
  background-size: cover;
  background-attachment: fixed;
  min-height: 100vh;
}
```

## 知っておくべき最新機能

### 解像度切り替えのためのimage-set()
```css
.hero {
  /* 古いブラウザへのフォールバック */
  background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  /* 最新のブラウザ */
  background-image: image-set(
    url("https://i.zr.io/ri/i/sahara.jpg?w=1200") 1x,
    url("https://i.zr.io/ri/i/sahara.jpg?w=2400") 2x
  );
}
```

### 安定した読み込みのためのaspect-ratio
```css
.hero {
  aspect-ratio: 21/9;
  background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200");
  background-size: cover;
}
```

### コンポーネントベースデザインのためのコンテナクエリ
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

## パフォーマンステクニック

1. **適切なサイズを使う**: 画像のサイズをコンテナのサイズに合わせる
   ```css
   /* 800px幅のコンテナ用 */
   .hero {
     background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=800");
   }
   ```

2. **フォールバック付きのWebPを使用**
   ```css
   .hero {
     background-image: url("https://i.zr.io/ri/i/sahara.jpg?w=1200&format=webp");
   }
   ```

3. **Intersection Observerでの遅延読み込み**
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
     background-color: #f0f0f0; /* プレースホルダー色 */
   }
   ```

## 一般的なパターン

### パララックス効果（JavaScript不要）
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

### ケンバーンズ効果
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

### グラデーションオーバレイテキスト保護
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

## ブラウザサポート（2024年）

- `image-set()`: 世界的サポート95％以上
- `aspect-ratio`: 世界的サポート95％以上
- コンテナクエリ: 世界的サポート89％以上
- `background-size: cover`: 世界的サポート98％以上

より広範な互換性を確保するために、モダンな構文の前に常に基本的なbackground-imageフォールバックを提供してください。

覚えておいてください：背景画像は装飾的です。画像に意味のあるコンテンツが含まれる場合は、より良いアクセシビリティとSEOのために`<img>`タグを使用してください。
