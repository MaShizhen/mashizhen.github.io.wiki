# js测试题

<!-- TOC -->

- [基础](#基础)
	- [`1. js的数据类型有几种？`](#1-js的数据类型有几种)
	- [`2. JS中let和const的区别`](#2-js中let和const的区别)
	- [`3. JS中如何将页面重定向到另一个页面？`](#3-js中如何将页面重定向到另一个页面)
	- [`4. 如何在JS中动态添加/删除对象的属性？`](#4-如何在js中动态添加删除对象的属性)
	- [`5. 使用js把id为test的节点设置隐藏`](#5-使用js把id为test的节点设置隐藏)
	- [`6. 如何通过类别名获取 dom 元素`](#6-如何通过类别名获取-dom-元素)
	- [`7. 使用函数计算两个数值的和`](#7-使用函数计算两个数值的和)
	- [`8. 当函数接受的参数大于18时，返回true，否则返回false`](#8-当函数接受的参数大于18时返回true否则返回false)
	- [`9. 获取字符串'safsadafdsawd'的长度`](#9-获取字符串safsadafdsawd的长度)
	- [`10. JS 中 == 和 === 区别是什么？给出例子`](#10-js-中--和--区别是什么给出例子)
	- [`11. 数组方法pop() push() unshift() shift() 的区别`](#11-数组方法pop-push-unshift-shift-的区别)
	- [`12. 绑定点击事件的方式?最少两种`](#12-绑定点击事件的方式最少两种)
	- [`13. 解释什么是JSON`](#13-解释什么是json)
	- [`14. 判断数组`](#14-判断数组)
	- [`15. forEach和map的区别`](#15-foreach和map的区别)
- [进阶](#进阶)
	- [`1. 把数组['a','b','a','c','b','e']去重复，至少两种方式`](#1-把数组abacbe去重复至少两种方式)
	- [`2. 使用两种方式，把字符串'hello.com'截取为'hello'`](#2-使用两种方式把字符串hellocom截取为hello)
	- [`3. JS中的匿名函数是什么？举例说明`](#3-js中的匿名函数是什么举例说明)
	- [`4. 解释JS中的事件冒泡和事件捕获`](#4-解释js中的事件冒泡和事件捕获)
		- [事件捕获](#事件捕获)
		- [事件冒泡](#事件冒泡)
	- [`5. 解释一下什么是箭头函数？`](#5-解释一下什么是箭头函数)
	- [`6. import 和 exports 是什么？`](#6-import-和-exports-是什么)
	- [`7. ajax请求的时候get和post方式的区别`](#7-ajax请求的时候get和post方式的区别)
	- [`8. 如何阻止事件冒泡`](#8-如何阻止事件冒泡)
	- [`9. 看下面代码，给出输出结果`](#9-看下面代码给出输出结果)
	- [`10. 看下列代码,输出什么?解释原因。`](#10-看下列代码输出什么解释原因)
	- [`11. javaScript的2种变量范围有什么不同？`](#11-javascript的2种变量范围有什么不同)
	- [`12. 写一个function，清除字符串前后的空格。`](#12-写一个function清除字符串前后的空格)
	- [`13. 程序中捕获异常的方法？`](#13-程序中捕获异常的方法)
	- [`14. js中的3种弹出式消息提醒（警告窗口，确认窗口，信息输入窗口）的命令式什么？`](#14-js中的3种弹出式消息提醒警告窗口确认窗口信息输入窗口的命令式什么)
	- [`15. Cookie、sessionStorage、localStorage的区别`](#15-cookiesessionstoragelocalstorage的区别)

<!-- /TOC -->

## 基础

### `1. js的数据类型有几种？`

String字符串，Number数字，Boolean布尔，Array数组，Object对象，undefined，Function函数

### `2. JS中let和const的区别`

在现代js中，let＆const是创建变量的不同方式。 在早期的js中，咱们使用var关键字来创建变量。 let＆const关键字是在ES6版本中引入的，其目的是在js中创建两种不同类型的变量，一种是不可变的，另一种是可变的。

const: `const用于创建一个不可变变量`。不可变变量是指其值在程序的整个生命周期中永不改变的变量。

let: `let用于创建一个可变变量`，可变变量是像var这样的普通变量，可以任意次数地更改。

### `3. JS中如何将页面重定向到另一个页面？`

```js
window.location.href ='https://www.baidu.com/'
window.location.replace("https://www.baidu.com/");
```

### `4. 如何在JS中动态添加/删除对象的属性？`

```js
const user = new Object();
// adding a property
user.name='Anil';
user.age  =25;
console.log(user);

// delete a property
delete user.age;
console.log(user);
```

### `5. 使用js把id为test的节点设置隐藏`

```js
const ele = document.getElementById('test')
ele.style.display = 'none'
```

### `6. 如何通过类别名获取 dom 元素`

```js
document.getElementsByClassName()
document.querySelector()
```

### `7. 使用函数计算两个数值的和`

```js
function add(x, y) {
	return x + y;
}

add(3, 5);
```

### `8. 当函数接受的参数大于18时，返回true，否则返回false`

```js
function atom(num) {
	if (num > 18) {
		return true;
	} else {
		return false;
	}
}
```

### `9. 获取字符串'safsadafdsawd'的长度`

```js
'safsadafdsawd'.length
```

### `10. JS 中 == 和 === 区别是什么？给出例子`

```txt
==	代表相同，只判断值是否相同
===	代表严格相同，不但判断值相同，还要判断类型是否相同

例如:
45 == '45'		为真
45 === '45'		为假
```

### `11. 数组方法pop() push() unshift() shift() 的区别`

```txt
push()尾部添加
pop()尾部删除
unshift()头部添加
shift()头部删除
```

### `12. 绑定点击事件的方式?最少两种`

```js
box.onlick = function () { }

box.addEventListener("click", function () { }, false);

<button onclick="xxx()"></button>
```

### `13. 解释什么是JSON`

```txt
(1)JSON 是一种轻量级的数据交换格式。

(2)JSON 独立于语言和平台，JSON 解析器和 JSON 库支持许多不同的编程语言。

(3)JSON的语法表示三种类型值，简单值(字符串，数值，布尔值，null),数组，对象
```

### `14. 判断数组`

```js
Array.isArray()
```

### `15. forEach和map的区别`

相同点

都是循环遍历数组中的每一项
forEach和map方法里每次执行匿名函数都支持3个参数，参数分别是item（当前每一项）、index（索引值）、arr（原数组）

不同点

map速度比forEach快
map会返回一个新数组，不对原数组产生影响,foreach不会产生新数组，
map因为返回数组所以可以链式操作，foreach不能

## 进阶

### `1. 把数组['a','b','a','c','b','e']去重复，至少两种方式`

```js
// 使用Set
Array.from(new Set(['a', 'b', 'a', 'c', 'b', 'e']));

// 使用循环
const arr = [];
['a', 'b', 'a', 'c', 'b', 'e'].forEach((item) => {
	if (arr.indexOf(item) === -1) {
		arr.push(item)
	}
})
```

### `2. 使用两种方式，把字符串'hello.com'截取为'hello'`

```js
'hello.com'.substring(0, 5)
'hello.com'.substr(0, 5)
'hello.com'.slice(0, 5)
```

### `3. JS中的匿名函数是什么？举例说明`

匿名函数：就是没有函数名的函数

```js
(function(x, y){
    alert(x + y);  
})(2, 3);
```

### `4. 解释JS中的事件冒泡和事件捕获`

事件捕获和冒泡: 在HTML DOM API中，有两种事件传播方法，它们决定了接收事件的顺序。两种方法是事件冒泡和事件捕获。第一个方法事件冒泡将事件指向其预期的目标，第二个方法称为事件捕获，其中事件向下到达元素。

#### 事件捕获

捕获过程很少被使用，但是当它被使用时，它被证明是非常有用的。这个过程也称为滴流模式。在这个过程中，事件首先由最外层的元素捕获，然后传播到最内部的元素。例如:

```html
<div>
  <ul>
    <li></li>
  </ul>
</div>
```

从上面的示例中，假设单击事件发生在li元素中，在这种情况下，捕获事件将首先处理div，然后处理ul，最后命中目标元素li。

#### 事件冒泡

冒泡的工作原理与冒泡类似，事件由最内部的元素处理，然后传播到外部元素。

```html
<div>
  <ul>
    <li></li>
  </ul>
</div>
```

从上面的例子中，假设click事件确实发生在冒泡模型中的li元素中，该事件将首先由li处理，然后由ul处理，最后由div元素处理。

### `5. 解释一下什么是箭头函数？`

箭头函数是在es6或更高版本中编写函数表达式的简明方法。箭头函数不能用作构造函数，也不支持this，arguments，super或new.target关键字，它最适合非方法函数。 通常，箭头函数看起来像 const function_name =（）=> {}

```js
const greet = () => {
	console.log('hello');
}
greet();
```

### `6. import 和 exports 是什么？`

import和exports 帮助开发者编写模块化的JS代码。使用import和exports，开发者可以将代码分割成多个文件。import只允许获取文件的某些特定变量或方法。可以导入模块导出的方法或变量。

### `7. ajax请求的时候get和post方式的区别`

```txt
Get和Post都是向服务器发送的一种请求，只是发送机制不同。


1. GET请求会将参数跟在URL后进行传递，而POST请求则是作为HTTP消息的实体内容发送给WEB服务器。当然在Ajax请求中，这种区别对用户是不可见的

2、GEt传输数据容量小，不安全，post传输数据内容大，更加安全；
```

### `8. 如何阻止事件冒泡`

```txt
ev.stopPropagation();
```

### `9. 看下面代码，给出输出结果`

```js
for (var i = 1; i <= 3; i++) {  //建议使用let 可正常输出i的值
	setTimeout(function () {
		console.log(i);
	}, 0);
};
```

答案：4 4 4。
原因：Javascript事件处理器在线程空闲之前不会运行。

### `10. 看下列代码,输出什么?解释原因。`

```js
var a = null;
alert(typeof a);
```

```txt
答案：object
解释：null是一个只有一个值的数据类型，这个值就是null。表示一个空指针对象，所以用typeof检测会返回”object”。
```

### `11. javaScript的2种变量范围有什么不同？`

全局变量：当前页面内有效

局部变量：函数方法内有效

### `12. 写一个function，清除字符串前后的空格。`

```js
function trim(str) {
	return str.replace(/^\s+/, '').replace(/\s+$/, '');
}
```

### `13. 程序中捕获异常的方法？`

```js
try {

} catch (e) {

} finally {

}
```

### `14. js中的3种弹出式消息提醒（警告窗口，确认窗口，信息输入窗口）的命令式什么？`

```txt
alert
confirm
prompt
```

### `15. Cookie、sessionStorage、localStorage的区别`

```txt
共同点：都是保存在浏览器端，并且是同源的

Cookie：cookie数据始终在同源的http请求中携带（即使不需要），即cookie在浏览器和服务器间来回传递。而sessionStorage和localStorage不会自动把数据发给服务器，仅在本地保存。cookie数据还有路径（path）的概念，可以限制cookie只属于某个路径下,存储的大小很小只有4K左右。 （key：可以在浏览器和服务器端来回传递，存储容量小，只有大约4K左右）
sessionStorage：仅在当前浏览器窗口关闭前有效，自然也就不可能持久保持，localStorage：始终有效，窗口或浏览器关闭也一直保存，因此用作持久数据；cookie只在设置的cookie过期时间之前一直有效，即使窗口或浏览器关闭。（key：本身就是一个回话过程，关闭浏览器后消失，session为一个回话，当页面不同即使是同一页面打开两次，也被视为同一次回话）
localStorage：localStorage 在所有同源窗口中都是共享的；cookie也是在所有同源窗口中都是共享的。（key：同源窗口都会共享，并且不会失效，不管窗口或者浏览器关闭与否都会始终生效）
```
