---
taskInputHash: fe4734252035019e
title: px ≠ 像素
description: 设备 px ≠ 浏览器 px ≠ 图片 px
sidebar_sort_priority: 900
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: zh
---
### 设备像素 ≠ 浏览器 px ≠ 图片 px

多亏了苹果，CSS 和 HTML 像素（`px`）**几乎总是映射到多个设备/打印像素**。我手机上的 devicePixelRatio 是 3.875；[你的是多少？](https://whatismyviewport.com/zh/) 

我的桌面设备的 devicePixelRatio 在浏览器缩放时会改变，但默认是 1.5（毕竟我的 `系统 > 显示 > 缩放` 是 150%）。

图像文件（排除 SVG）解码为像素网格。**要让图像像素以 1:1 的比例完美显示到设备像素上是令人恼火的困难 - 但使用 `srcset` 可以逼近**，此外如果你确实有充分理由需要完美映射，那么在加载后使用一点 JavaScript 可以调整 html 元素的大小，尽管这些禁忌的技巧在这里不会揭示。

> 其他绝对[单位（in, pc, pt, mm, cm, Q）](https://developer.mozilla.org/zh/docs/Web/CSS/length) 是根据 CSS 像素数量定义的，并假装所有设备都是 96dpi。开发者避免使用绝对单位，因为通常使用源自字体大小或视口/容器尺寸的单位更好。如果用户调整他们的 `辅助功能 > 文本大小` 倍数、浏览器缩放或旋转设备，不匹配的单位可能会破坏布局。不用说，在发布你的网站之前，你应该执行所有这些操作。
