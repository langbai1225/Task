# JavaScript 入门笔记

> JS 负责网页的交互，HTML 管结构，CSS 管样式，JS 管行为

## 一、JS 是什么

JavaScript 是一门运行在浏览器里的**编程语言**，用来让网页「动起来」。

- HTML：页面上有什么
- CSS：页面长什么样
- JS：点击之后发生什么

它是真正的编程语言，有变量、判断、循环、函数。

## 二、怎么把 JS 用起来

### 方式 1：写在 HTML 里

```html
<script>
    alert("你好");
</script>
```

一般放在 `</body>` 前面，保证页面元素先加载。

### 方式 2：单独建 .js 文件（推荐）

新建 `main.js`，在 HTML 里引入：

```html
<script src="main.js"></script>
```

### 怎么看到结果

- `console.log()` 输出到浏览器 F12 的 Console 面板
- `alert()` 弹出一个提示框

```js
console.log("这条信息在控制台里");
alert("这条会弹窗");
```

## 三、变量

用 `let` 声明可以改的值，用 `const` 声明不会再变的值。

```js
let age = 18;
age = 19;        // 可以改

const name = "小明";
// name = "小红"; // 报错，const 不能再赋值
```

规则：**能用 const 就用 const，需要改再用 let**，基本不用 `var`。

变量名不能数字开头，不能有空格，区分大小写。

## 四、数据类型

| 类型 | 例子 | 说明 |
| :--- | :--- | :--- |
| 数字 number | `18`、`3.14` | 不分整数小数 |
| 字符串 string | `"你好"`、`'abc'` | 用引号包起来 |
| 布尔 boolean | `true`、`false` | 只有两个值 |
| 数组 array | `[1, 2, 3]` | 用中括号，存一串数据 |
| 对象 object | `{ name: "小明" }` | 用花括号，存键值对 |
| 空值 null / undefined | `null`、`undefined` | 表示没有值 |

用 `typeof 变量` 可以查看类型。

```js
console.log(typeof 18);   // number
console.log(typeof "abc"); // string
```

## 五、常用操作

### 1. 运算符

```js
let a = 10;
let b = 3;

console.log(a + b);  // 13 加
console.log(a - b);  // 7  减
console.log(a * b);  // 30 乘
console.log(a / b);  // 3.33 除
console.log(a % b);  // 1  取余
```

字符串用 `+` 可以拼接：

```js
let msg = "你好，" + "小明"; // "你好，小明"
```

模板字符串更省事（用反引号）：

```js
let name = "小明";
console.log(`你好，${name}！`);
```

### 2. 条件判断

```js
let score = 85;

if (score >= 90) {
    console.log("优秀");
} else if (score >= 60) {
    console.log("及格");
} else {
    console.log("不及格");
}
```

比较时用 `===`，不要用 `==`（`==` 会自动转换类型，容易出坑）。

### 3. 循环

```js
for (let i = 1; i <= 5; i++) {
    console.log(i);  // 1 2 3 4 5
}
```

```js
let i = 0;
while (i < 3) {
    console.log(i);
    i++;
}
```

## 六、函数

把一段重复用的代码装起来。

```js
function add(a, b) {
    return a + b;
}

console.log(add(2, 3)); // 5
```

- `function` 声明函数
- 括号里是参数
- `return` 返回结果，遇到 return 函数就结束

箭头函数写法更短：

```js
const add = (a, b) => a + b;
```

## 七、数组常用方法

```js
const arr = [1, 2, 3, 4];

arr.push(5);        // 末尾加，返回新长度
arr.pop();          // 删末尾
arr.length;         // 长度
arr[0];             // 取第一个，从 0 开始
```

遍历和加工：

```js
arr.forEach(item => {
    console.log(item);
});

const double = arr.map(item => item * 2);   // 每个乘 2，返回新数组
const big = arr.filter(item => item > 2);   // 只留大于 2 的
```

- `forEach`：只是挨个处理，没有返回值
- `map`：处理后返回新数组
- `filter`：按条件筛选，返回新数组

## 八、对象

```js
const user = {
    name: "小明",
    age: 18,
    sayHi: function () {
        console.log("大家好");
    }
};

console.log(user.name);  // 小明
console.log(user["age"]); // 18
user.sayHi();
```

## 九、DOM 操作（重点）

DOM 就是用 JS 去操作页面上的元素。

### 1. 选中元素

```js
const box = document.querySelector(".box");
const btn = document.querySelector("#btn");
```

`querySelector` 里写 CSS 选择器，规则和写 CSS 一样。

### 2. 改内容、改样式

```js
box.textContent = "新的文字";       // 改文字
box.innerHTML = "<strong>加粗</strong>"; // 改 HTML
box.style.color = "red";            // 改样式
box.classList.add("active");        // 加类名
box.classList.remove("active");     // 删类名
```

### 3. 事件：点击之后做事

```js
const btn = document.querySelector("#btn");

btn.addEventListener("click", function () {
    alert("你点了我");
});
```

常用事件：`click` 点击、`input` 输入、`submit` 表单提交。

## 十、一个小例子

```html
<button id="btn">点我</button>
<p id="text">还没点</p>

<script>
    const btn = document.querySelector("#btn");
    const text = document.querySelector("#text");

    btn.addEventListener("click", () => {
        text.textContent = "你点了一下！";
        text.style.color = "red";
    });
</script>
```

## 十一、建议

1. 先学会 `console.log` 调试，报错先看控制台
2. 变量默认写 `const`，需要改再换 `let`
3. 比较统一用 `===`
4. 数组从 0 开始数，`arr[0]` 是第一个
5. 报 `Cannot read properties of null` 一般是没选到元素，检查 class / id 是否写错
6. 每天写一个小练习，比看十遍教程有用

## 十二、总结

- JS 让网页能响应用户操作
- 三件套：变量存数据、函数做事情、DOM 改页面
- 最常用组合：`querySelector` 选中 → 改内容 → `addEventListener` 绑事件
