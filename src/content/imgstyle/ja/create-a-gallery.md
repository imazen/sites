---
taskInputHash: 013b838bd539c618
title: |-
  記事のタイトルと説明も注意深く翻訳してください。`&` や `<` や `>` を使用しないでください。

   ギャラリーを作成する
description: ウェブサイトにギャラリーを作成する方法
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: ja
---
ウェブサイトに画像ギャラリーを作成する一般的な手順は以下の通りです：
1. 画像ギャラリー用の新しいHTMLファイルを作成します。ファイル名は「gallery.html」などにするとよいでしょう。
2. ファイルにHTMLの構造を追加します。通常、これはタイトルや必要なCSSスタイルシートを含むヘッドセクション、および実際のギャラリーを追加するボディセクションを含みます。
3. `<div>`タグを使用して、ギャラリー用のコンテナーを作成します。後でスタイルを適用できるように、IDまたはクラスを付与します。
4. コンテナーの中に、`<img>`タグを使って個々の画像要素を追加します。画像ファイルパスまたはURLをソース属性に設定し、必要に応じてaltテキストやキャプションを追加します。
5. CSSを使ってギャラリーをスタイリングします。display、width、height、margin、padding、borderなどのプロパティを使用して、ギャラリーのレイアウトや外観を調整できます。

以下は、シンプルな画像ギャラリーを作成するためのコード例です：

```html
<!DOCTYPE html>
<html>
<head>
	<title>私の画像ギャラリー</title>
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
			object-fit: cover;  /* 画像は同じサイズでなくてもアスペクト比を維持 */
			border: 2px solid black;
		}
	</style>
</head>
<body>
	<div class="gallery">
		<img src="image1.jpg" alt="画像 1">
		<img src="image2.jpg" alt="画像 2">
		<img src="image3.jpg" alt="画像 3">
		<img src="image4.jpg" alt="画像 4">
		<img src="image5.jpg" alt="画像 5">
		<img src="image6.jpg" alt="画像 6">
	</div>
</body>
</html>
```

この例では、ギャラリーのコンテナーはクラス「gallery」を持ち、flexboxを使用して画像をグリッドに配置しています。各画像は幅300px、高さ200px、マージン10px、境界線は2pxの黒の実線を持っています。`object-fit`プロパティを使用して、画像が同じサイズでなくてもアスペクト比を維持するようにしています。

あなたの特定のニーズやデザインの好みに合わせて、このコードをカスタマイズできます。
