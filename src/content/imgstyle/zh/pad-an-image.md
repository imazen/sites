---
taskInputHash: 3fcbc6c3387846c5
title: 填充图像
description: 如何使用CSS和纵横比居中填充图像
date_published: '2027-01-01'
date_modified: '2027-01-01'
lang: zh
---
以下是如何使用CSS和纵横比来居中和填充图像的方法：
1. 首先，需要将图像包裹在一个容器元素中，例如`<div>`或`<figure>`。这样可以对容器应用样式，从而影响内部的图像。
2. 将容器的`position`属性设置为`relative`。这将使您能够在容器内定位图像。
3. 向容器添加一个`::after`伪元素。这将用于保持图像的纵横比并创建填充。
4. 将`::after`伪元素的`content`属性设置为空字符串。这是创建该元素所必需的。
5. 将`::after`伪元素的`padding-bottom`属性设置为与图像纵横比相对应的百分比值。例如，如果您的图像具有4:3的纵横比，则应该将填充值设置为`75%`（因为3/4 = 0.75）。这将在图像下面创建填充。
6. 将`::after`伪元素的`position`属性设置为`absolute`。这将在容器内定位元素。
7. 将`::after`伪元素的`top`、`left`、`bottom`和`right`属性设置为`0`。这将使元素填满容器，从而创建填充。
8. 最后，将图像本身的`position`属性设置为`absolute`。这将使您能够使用`top`、`left`、`bottom`和`right`属性将图像居中在容器中。

以下是用于带有4:3纵横比的图像的CSS代码示例：

```css
.container {
  position: relative;
  width: 100%;
}

.container::after {
  content: "";
  display: block;
  padding-bottom: 75%; /* 4:3 纵横比 */
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
}

img {
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
  margin: auto;
  max-width: 100%;
  max-height: 100%;
}
```

在此示例中，`.container`元素是图像的容器。`::after`伪元素用于创建填充并保持图像的纵横比。`img`元素设置为`position: absolute`，因此可以使用`top`、`left`、`bottom`和`right`属性将其居中在容器中。

通过将图像的`max-width`和`max-height`属性设置为`100%`，图像将在保持其纵横比的同时缩放以适应可用空间。这意味着`::after`伪元素创建的填充将始终与图像的大小成比例。
