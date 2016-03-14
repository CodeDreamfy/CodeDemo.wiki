##"use strict"的作用是让js进入到严格模式
----
###在严格模式里面主要有以下特征：
"use strict";
* 全局变量显式声明
* 禁止使用with语句
* 禁止this关键字指向全局对象
```javascript
function f(){
　　return !this;
} 
// 返回false，因为"this"指向全局对象，"!this"就是false
function f(){ 
　　"use strict";
　　return !this;
} 
// 返回true，因为严格模式下，this的值为undefined，所以"!this"为true。
```
因此，使用构造函数时，如果忘了加new，this不再指向全局对象，而是报错。
```javascript
function f(){
　　"use strict";
　　this.a = 1;
};
f();// 报错，this未定义
```

js实现只允许构造无法直接调用和只能直接调用无法构造

只允许构造无法直接调用
```javascript
function obj(){
  "use strict";
  this.name = 'aaa';
}
new obj();
obj(); //报错
```

只允许直接调用无法构造
```javascript
function obj(){
  try {
    if( this !== window){
      throw new Error();
      return false;
    }
  }catch(e){
    console.dir(e)
  }
}
new obj(); //报错
obj() 
```
原理，其实第一种是应用了js的严格模式的特性，在严格模式下，直接调用的时候是obj();其实应该是window.obj();而严格模式下是不允许this直接指向window的;
```javascript
function f(){
 　　"use strict";
　　return !!this;
}
f();
输出：false
function f(){
 　　//"use strict";
　　return !!this;
}
f();
输出：true
```

参考链接

https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Strict_mode  (MDN)