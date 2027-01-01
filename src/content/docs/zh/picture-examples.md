---
taskInputHash: 80db1a7746857289
title: 使用 `<picture>` 元素的示例
description: 提供使用 `<picture>` 元素的示例，涉及响应式图片、艺术指导和不同的图像格式
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: zh
---
以下是一些使用 `<picture>` 元素的示例及其解释：

1\. 响应式图片示例：

```html
<picture>
  <source srcset="image-large.jpg" media="(min-width: 768px)" />
  <source srcset="image-medium.jpg" media="(min-width: 480px)" />
  <img src="image-small.jpg" alt="An image" />
</picture>
```

解释：在此示例中，使用 `<picture>` 元素为不同屏幕尺寸提供不同的图像来源。`<source>` 元素使用 "srcset" 属性和 "media" 属性指定条件来确定使用哪个图像来源。`<img>` 元素用作旧版浏览器的回退选项，或者当 `<source>` 元素中指定的条件不满足时使用。

2\. 艺术指导示例：

```html
<picture>
  <source srcset="image-wide.jpg" media="(orientation: landscape)" />

  <img src="image-portrait.jpg" alt="An image" />
</picture>
```

解释：在此示例中，使用 `<picture>` 元素根据设备的方向提供不同的图像来源。`<source>` 元素设置了 "media" 属性为 "(orientation: landscape)"，为宽屏提供图像来源，而 `<img>` 元素为纵向屏幕指定图像来源。

3\. 不同图像格式示例：

```html
<picture>
  <source srcset="image.webp" type="image/webp" />

  <source srcset="image.png" type="image/png" />

  <img src="image.jpg" alt="An image" />
</picture>
```

解释：在此示例中，使用 `<picture>` 元素为不同的图像格式提供不同的图像来源。`<source>` 元素使用 "srcset" 属性和 "type" 属性来指定不同的图像格式。`<img>` 元素用作不支持 `<picture>` 元素的旧版浏览器的回退选项。

## 断点

在响应式设计中，断点用于定义网站或应用程序布局在视口大小变化时应如何更改。断点通常通过 CSS 中的媒体查询来定义，这些查询根据屏幕宽度应用不同的样式。这些断点可以与 `<picture>` 元素结合使用，为不同的屏幕尺寸提供不同的图像来源。

例如，在上面的第一个示例中，我们使用 `media` 属性指定在哪些屏宽下应使用每个图像来源。当屏幕宽度大于或等于 768 像素时，将使用 `image-large.jpg` 来源；当屏幕宽度大于或等于 480 像素但小于 768 像素时，将使用 `image-medium.jpg` 来源；当屏幕宽度小于 480 像素时，将使用 `image-small.jpg` 来源。这使我们可以为每个设备提供适当大小的图像，减少页面加载时间并改善用户体验。

断点可以定义在任意屏幕尺寸，且可以使用多个断点来创建适应各种设备的布局。通过将断点与 `<picture>` 元素结合使用，可以创建在任何设备上都很出色的灵活和响应式设计。
