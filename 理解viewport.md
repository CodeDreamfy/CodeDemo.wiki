### 概念

#### 屏幕尺寸
屏幕实际尺寸的对角线长度，单位是英寸，1英寸=2.54厘米
#### 屏幕分辨率
屏幕上在横纵上的像素点数，单位是px，1px指的是1像素点，注意区别的是 1px指的是物理像素，不是我们css里面的1px
#### 屏幕像素密度
屏幕上每英寸可以显示的像素点的数量，单位是ppi，与屁股木分辨率有关，单一条件变化下，当屏幕越小，屏幕单位内像素密度越大，密度计算公式为：屏幕对角分辨率/屏幕尺寸

![分辨率](http://ww2.sinaimg.cn/mw690/a918db34jw1f5xswmiucij209l0fzdfy.jpg)

勾股定理算出对角线的分辨率：√(1920²+1080²)≈2203px
对角线分辨率除以屏幕尺寸：2203/5≈440dpi。

#### ppi与dpi的区别
ppi指的是单位英寸内的像素密度，dpi指的是打印机单位英寸内的针点打印密度。这两种区别不大，只是android更喜欢叫dpi，ios喜欢叫ppi；
#### dp，dip
密度独立像素，可以想象成是一个物理尺寸，使同样的设置在不同手机上显示的效果看起来是一样的

>在android中，以160dpi为基准，1px=1dp，如果密度是320dpi，则2px=1dp

Android和IOS都会通过转换系数让控件适应屏幕的尺寸。一个按钮给了44\*44dp的大小，在160dpi密度的时候，按钮就是44\*44px大小；在320dpi密度的时候，按钮就是88\*88px的大小。不需要我们去书写多套尺寸

>px：就是通常所说的像素，使网页设计中使用最多的长度单位。将显示器分成非常细小的方格，每个方格就是一个像素。（网页重构中使用的px和屏幕分辨率的px不一定是一样的大小。）

![](http://ww1.sinaimg.cn/mw690/a918db34jw1f5y1s3erjdj20i902lwf5.jpg)

#### viewpoint
手机浏览器是把页面放在一个虚拟的“窗口”（viewport）中，窗口可大于或小于手机的可视区域，一般手机默认viewport大于可视区域。这样不会破坏没有针对手机浏览器优化的网页的布局，用户可以通过平移和缩放来看网页的其他部分。

简单的理解，viewport是严格等于浏览器的窗口。在桌面浏览器中，viewport就是浏览器窗口的宽度高度。但在移动端设备上就有点复杂。
移动端的viewport太窄，为了能更好为CSS布局服务，所以提供了两个viewport:虚拟的*viewportvisualviewport*和布局*viewportlayoutviewport*。
```js
<mete name="viewport" content="width=device-width initial-scale=1.0 maximum-scale=1.0 user-scalable=no" />
```

![](http://ww4.sinaimg.cn/mw690/a918db34jw1f5y14ah9lzj20go06labz.jpg)


网页重构时使用的单位px，就是通常所说的像素，是网页设计中使用最多的长度单位。将显示器分成非常细小的方格，每个方格就是一个像素（这和我们理解的屏幕分辨率的1920px\*1080px的px是不同的）。不同设置下，方格的大小不一样。
例如iPhone4S如果不设置viewport，他就会默认是980px，就像把屏幕分成980份（不是屏幕分辨率的640px哦！）。如果设置一个元素为100px\*100px，看起来就是屏幕的100/980

#### 设备像素比(device pixel ratio)
设备像素比简称为dpr，其定义了物理像素和设备独立像素的对应关系。它的值可以按下面的公式计算得到：
>设备像素比 ＝ 物理像素 / 设备独立像素

在JavaScript中，可以通过window.devicePixelRatio获取到当前设备的dpr。而在CSS中，可以通过-webkit-device-pixel-ratio，-webkit-min-device-pixel-ratio和 -webkit-max-device-pixel-ratio进行媒体查询，对不同dpr的设备，做一些样式适配(这里只针对webkit内核的浏览器和webview)。



iPhone6的屏幕分辨率是1334\*750px，屏幕尺寸是4.7，ppi是326，所以系数是2x，那device-width就等于750/2=375px。
iPhone6sPlus的屏幕分辨率是2208\*1242，屏幕尺寸是5.5，ppi是401，系数是3x，


### 理解
当未设置viewport的时候，窗口默认宽度一般是980px，如果设置一个100\*100的div，那么会显示的很小100/980;

当设置了viewport的时候，强制viewport的宽度等于设备宽度，如：iPhone6的设备宽度是375px；


以前的设计稿都是以640宽度设计的，因为那个时候只有iPhone4s、iPhone5，后来有了iPhone6，所有设计psd的时候，宽度随意，640或者750都可以。

适应视网膜屏幕分辨率的方法

对于png、jpg、gif的基本思路是创建一个放大两倍的图片新版本，使用优化工具优化：[imageoptim](https://imageoptim.com/mac)、[tinypng](tinypng.com)压缩，
判断是否需要手动继续进行锐度或者细节的优化，对于图标的话可能需要。

如果不需要继续优化->是否是作为背景图片，如果不是则使用缩放后的图片，然后宽高按照原图片的大小设置属性或者css



不管是否都需要变为css背景图片，加上css媒体查询语句，以适应视网膜屏以及高dpi的屏幕：
```css
@media only screen and (-moz-min-device-pixel-ratio: 1.5), 
       only screen and (-o-min-device-pixel-ratio: 1.5),
       only screen and (-webkit-min-device-pixel-ratio: 1.5),
       only screen and (min-device-pixel-ratio: 1.5), 
       only screen and (min-resolution: 1.5dppx) {
         <css selector>: { 
            background-image: url(scaled image)
         }
}
```
如果是作为背景图片->如果是作为雪碧图则需要加：`background-size: wxpx hxpx;`否则：`background-size: 100%;`

