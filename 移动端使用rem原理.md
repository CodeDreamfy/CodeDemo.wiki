普通适应屏幕的方式：

1.  简单一点的页面，一般高度直接设置成固定值，宽度一般撑满整个屏，margin: 0 auto。
2. 稍复杂一些的是利用百分比设置元素的大小来进行适配，或者利用flex等css去设置一些需要定制的宽度。
3. 再复杂一些的响应式页面，需要利用css3的media query属性来进行适配，大致思路是根据屏幕不同大小，来设置对应的css样式。

rem是依据根节点元素的字体大小来设定的，__移动端默认字体大小是16px__，那么10rem默认就是160px。
#### rem基准值计算
1. 由于我们所写出的页面是要在不同的屏幕大小设备上运行的
2. 所以我们在写样式的时候必须要先以一个确定的屏幕来作为参考，这个就由我们拿到的视觉稿来定
3. 假如我们拿到的视觉稿是以iphone6的屏幕为基准设计的
4. iPhone6的屏幕大小是375px,iPhone4/4s,5/5s屏幕宽度是320，
因此目前我们的rem基准值是：37.5px
```css
rem = window.innerWidth/10     /*37.5px*/
```
>为什么要除以10呢，其实这个值是随便定义的,因为不想让html的font-size太大，当然也可以选择不除，只要在后面动态js计算时保证一样的值就可以

#### 如何通过css动态的设置html的fontSize？
* 通过css的media query去匹配
```css
@media (min-device-width : 375px) and (max-device-width : 667px) and (-webkit-min-device-pixel-ratio : 2){
      html{font-size: 37.5px;}
}
```
* 利用js去动态的去计算rem的基准值
```js
document.getElementsByTagName('html')[0].style.fontSize = window.innerWidth / 10 + 'px';
```
设计稿以iPhone6为准的话，dpr是2，那么我们拿到设计稿的时候，都会将设计稿的标注或者自己量出来的尺寸/2，这是因为：
1. 设计给的稿子双倍的原因是iphone6这种屏幕属于高清屏，也即是设备像素比(device pixel ratio)dpr比较大，所以显示的像素较为清晰。
2. 一般手机的dpr是1，iphone4，iphone5这种高清屏是2，iphone6s plus这种高清屏是3，可以通过js的window.devicePixelRatio获取到当前设备的dpr，所以iphone6给的视觉稿大小是（*2）750×1334了。
3. 拿到了dpr之后，我们就可以在viewport meta头里，取消让浏览器自动缩放页面，而自己去设置viewport的content例如（这里之所以要设置viewport是因为我们要实现border1px的效果，假如我给border设置了1px，在scale的影响下，高清屏中就会显示成0.5px的效果）
>window.devicePixelRatio是一个只读属性，它返回的是一个物理像素在当前显示的设备(垂直)上的一个独立像素的比例。没有回调函数或者是事件来监听这个值的改变.

```js
meta.setAttribute('content', 'initial-scale=' + 1/dpr + ', maximum-scale=' + 1/dpr + ', minimum-scale=' + 1/dpr + ', user-scalable=no');
```
配合sass或者less就比较方便了：
```sass
@function px2rem($px){
    $rem : 75px;
    @return ($px/$rem) + rem;
}
```
双倍屏幕下就是375*2/100 = 75，这样就可以完全按照视觉稿上的尺寸来了。不用在/2了，这样做的好处是：

1. 解决了图片高清问题。
2. 解决了border 1px问题（我们设置的1px，在iphone上，由于viewport的scale是0.5，所以就自然缩放成0.5px）

在iphone6下的例子：
我们使用动态设置viewport，在iphone6下，scale会被设置成1/2即0.5，其他手机是1/1即1.

```js
meta.setAttribute('content', 'initial-scale=' + 1/dpr + ', maximum-scale=' + 1/dpr + ', minimum-scale=' + 1/dpr + ', user-scalable=no');
```

以上原文转自[这里](http://www.alloyteam.com/2016/03/mobile-web-adaptation-tool-rem/)

依据上面的方案，目前自己所使用的rem方案优化版本：
1. 使用淘宝的flexible.js库，但是貌似不在继续维护了-主要做了设置根节点字体和缩放。
2. 使用简易js动态计算根节点字体大小
```js
!(function(doc, win) {
    var timer, docEle = doc.documentElement,
    evt = "onorientationchange" in window ? "orientationchange": "resize",
    setFontSize = function() {
        var width = docEle.clientWidth;
        var rem = 750 / 10;
        width && (docEle.style.fontSize = ((width / 750) * rem) + "px");
    };
    win.addEventListener(evt,
    function() {
        clearTimeout(timer);
        timer = setTimeout(setFontSize, 200);
    },
    false);
    doc.addEventListener("DOMContentLoaded", setFontSize, false);
  }(document, window));
```
> 上面两种都使用了gulp通过将px2rem了。
不使用rem解决可以用另一种办法，通过判断屏幕dpr然后进行页面zoom缩放，这种方式比较简单，但是不适合做全屏。