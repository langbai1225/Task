# CSS 入门笔记

> CSS 负责网页的样式，HTML 负责内容，CSS 负责好看

## 一、CSS 是什么

CSS 全称层叠样式表，用来给 HTML 加颜色、改字体、调大小、排位置。

一句话：**HTML 搭骨架，CSS 穿衣服。**

基本写法只有一种：

```css
选择器 {
    属性: 值;
}
```

例：让所有段落变红、字号 16px

```css
p {
    color: red;
    font-size: 16px;
}
```

注意：属性后面要加分号 `;`，最后一个也不能漏。

## 二、怎么把 CSS 用起来

### 方式 1：写在标签里（行内样式）

```html
<p style="color: red;">文字</p>
```

临时改一下很方便，但写多了很乱。

### 方式 2：写在 `<style>` 里（内部样式）

```html
<head>
    <style>
        p {
            color: red;
        }
    </style>
</head>
```

适合只有一个页面的练习。

### 方式 3：单独建 .css 文件（推荐）

新建 `style.css`，在里面写样式，然后在 HTML 的 `<head>` 里引入：

```html
<link rel="stylesheet" href="style.css">
```

以后所有页面都能用同一个文件，改一处全站生效。

## 三、选择器：怎么选中要改的元素

### 1. 标签选择器

写标签名，选中的是所有这个标签。

```css
p {
    color: blue;
}
```

### 2. 类选择器（最常用）

HTML 里写 `class="box"`，CSS 里用 `.box` 选中。

```html
<div class="box">内容</div>
```

```css
.box {
    color: green;
}
```

类名可以给很多个元素一起用，所以实际开发几乎都靠它。

### 3. id 选择器

HTML 里写 `id="top"`，CSS 里用 `#top` 选中。

```css
#top {
    background: yellow;
}
```

一个页面里 id 不能重复。

### 4. 空格表示「里面的」

`.box p` 表示选中 `.box` 里面的所有 `p`。

## 四、最常用的几个属性

### 颜色

```css
.box {
    color: #333;        /* 文字颜色 */
    background: #f5f5f5; /* 背景颜色 */
}
```

颜色可以写 `red` 这种名字，也可以写 `#333333`。

### 文字

```css
.box {
    font-size: 16px;    /* 字号 */
    font-weight: bold;  /* 加粗 */
    text-align: center; /* 居中 */
}
```

### 大小和边框

```css
.box {
    width: 300px;
    height: 200px;
    border: 1px solid #ccc;
    border-radius: 8px;   /* 圆角 */
}
```

`border-radius: 50%` 可以把正方形变成圆。

### 内外边距

```css
.box {
    padding: 20px;  /* 内容和边框之间的距离 */
    margin: 20px;   /* 盒子和盒子之间的距离 */
}
```

记法：**padding 往里撑，margin 往外推。**

## 五、盒模型（新手最容易懵的点）

每个元素都是一个盒子，从里到外是：

1. 内容（宽高）
2. padding 内边距
3. border 边框
4. margin 外边距

默认情况下，你写 `width: 300px` 只是内容区 300px，加上 padding 和 border 后盒子会变宽。

所以一般开头先加一句：

```css
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}
```

- `border-box`：宽高包含内边距和边框，算起来省心
- 清零 margin / padding：去掉浏览器默认留白

## 六、简单布局

### 让元素横着排、整体居中

```css
.container {
    display: flex;
    justify-content: center; /* 横向居中 */
    align-items: center;     /* 纵向居中 */
    gap: 16px;               /* 元素之间的间距 */
}
```

给父元素写上 `display: flex`，里面的子元素就会自动排成一行。

### 显示与隐藏

```css
.box {
    display: none; /* 隐藏，不占位置 */
}
```

## 七、建议

1. 先写结构，再写样式，别边写边调
2. 类名起得看得懂：`.nav`、`.card`、`.btn`
3. 样式改不动时，按 F12 打开开发者工具看是谁覆盖了
4. 不要一上来背所有属性，用到哪个查哪个
5. 每个属性单独一行，代码清爽好改

## 八、总结

- CSS = 选择器 + 一堆属性
- 选中元素靠 class，改样子靠 color / font-size / background / border
- 盒子四件套：width、height、padding、margin
- 布局先用 flex 上手最快

