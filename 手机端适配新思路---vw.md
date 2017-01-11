### 屏幕适配

meta中

```javascript
<meta  content="width=device-width, minimum-scale=1.0, maximum-scale=1.0, user-scalable=no"/>
```

不加`initial-scale=1`是因为存在权重问题，这里加了meta后是不存在多倍屏，统一都是单倍屏了。

#### 思路

100vw是viewport，可视区域的大小；

设计稿的宽度/2 //一般设计稿的宽度是按照iPhone6来设计的，而iPhone6是双倍屏

假设设计稿尺寸为750px，那么计算公式为：

```scala
(750/2)/100vw  //计算出来的值为 1vw = ?px
```

假定我们以100px作为root节点字体大小，主要是为了方便计算。

```scala
?vw *(1vw*px) = 100px
```

上面两个公式主要算出的是：首先计算出1vw等于多少px，然后我们以100px为基准值，算出100px等于多少的vw，最后我们在html根节点设置字体大小就好了

```css
html {
  font-size: 26.66vw;
}
/*
  有一个宽度为100px的div，字体大小为20px
*/
div {
  width: 1rem; font-size: 0.2rem;
}
```

目前vw，vh支持程度都很好

Android 4.4 + ,IOS safari 9.3 +

如果不支持vw，vh我们只需要通过js动态的计算就好了

##### js计算

```javascript
//document.documentElement.clientWidth
//window.innerWidth
function testStyle(style) { 
    var prefix = ['webkit', 'Moz', 'ms', 'o'], 
        i, 
        humpString = [], 
        htmlStyle = document.documentElement.style, 
        _toHumb = function (string) { 
            return string.replace(/-(\w)/g, function ($0, $1) { 
                return $1.toUpperCase();
            }); 
        }; 
 
        for (i in prefix){
            humpString.push(_toHumb(prefix[i] + '-' + style)); 
            humpString.push(_toHumb(style)); 
            for (i in humpString){
                if (humpString[i] in htmlStyle){
                    return true;
                }
            }
            return false; 
        }
}

if(!testStyle('vw')){
    function resize(){
        // device-width
        var clientWidth = (document.documentElement || document.body).clientWidth;
        var htmlDom = document.getElementsByTagName("html")[0];
        htmlDom.style.fontSize = 100 * (clientWidth / 640) + "px";
    }
    resize();
    window.addEventListener("resize", resize);
}
```

另一种思路是通过媒体查询来控制

```css
/* 早期的 安卓 4.4 以下的手机尺寸不会很大, 使用 hack 技术 */
@media screen and (max-width: 320px) {
  html {
    font-size: 100px; /* 给 html 默认的 font-size */
    font-size: 31.25vw; /* 万一 当前的安卓手机支持 vw 就用 vw 覆盖上面的 css 属性 */
  }
  body{
    width: 6.4rem; /* 设置 body 最大宽度 */
    margin: 0 auto; /* 左右居中 */
  }
}
```

