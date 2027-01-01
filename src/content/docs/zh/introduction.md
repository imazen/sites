---
taskInputHash: 9d78a2194a5cbb21
title: srcset 和 <img> 尺寸
description: 2023 年高效且有主见的响应式图片指南
sidebar_sort_priority: 1000
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: zh
---

**2023 年高效且有主见的图片指南**

查看侧边栏以获取深入内容。这是一个快速参考，用于升级那些 `<img>` 标签以处理现代设备的各种尺寸和像素密度。你应该[知道像素 != 像素](/zh/pixels-not-pixels)，而 `devicePixelRatio` 更可能是 3.875 而不是 1:1。现代手机为了可读性假装是 320-428px 宽（在 CSS 像素中），但每个 CSS 像素有多个设备像素。

> 如果您的图像尺寸从不变化，无论您如何缩小浏览器窗口，您都应该使用[密度描述符](/zh/density-descriptors)。这通常适用于徽标、图标和按钮。

你知道你的[断点](/zh/breakpoints)是什么吗？你需要这些数字来微调下面的解决方案——至少需要主要内容区域停止增长时的视口宽度断点。

### 简便方法

```html

<img src = "img.jpg?w=480" 
        srcset="img.jpg?format=webp&w=480 480w, 
                img.jpg?format=webp&w=800 800w, 
                img.jpg?format=webp&w=1200 1200w, 
                img.jpg?format=webp&w=1600 1600w, 
                img.jpg?format=webp&w=2000 2000w"

        sizes="(max-width: 700px) 100vw, 800px" alt="骑自行车的狗" />

<!-- 我们假设你有一个断点在 700px。 
     在这个视口宽度以下，该图像占据 100% 的宽度，但
     当视口更大时，图像被限制在 800 CSS 像素 -->

<!-- 这假设你使用的是兼容 RIAPI 的图像服务器，例如 Imageflow。
     按需生成图像变体对于开发者的理智是至关重要的。 -->
```
