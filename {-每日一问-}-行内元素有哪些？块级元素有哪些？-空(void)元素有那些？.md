###内联(行内)元素与块级元素
常用的内联元素有：span、a、b、img、strong、em、input、label、select、textarea等。

常用的块级元素有：div、h1-h6、hr、p、ul、ol、li、table、form等

####表现/区别/转换：
__表现___

*	行间元素特性是尽可能的包紧里面的内容，高度为其内容高度，并且其中的空白元素也会占据一定的距离。
* 块级元素高度是其内容高度，宽度与其父元素等宽，默认占满全屏100%，（若做全屏用，可省去使用width:100%;默认占满），因为其宽度占满导致其独占一行。

__区别__

*	块级元素可以通过css设置width、height、内边距、外边距，其设置结果影响文档流布局效果，且独占一行。
* 	内联元素设置width、height、padding-top、padding-botttom、margin-top、margin-bottom等是无效的，且多个内联元素会并列在一行，有一个例外就是img、input是可以设置这些属性的，这里就扯到了替换元素与不可替换元素了。

内联元素默认的display状态是inline,可以对其设置为inline-blick、block来模拟块级元素，但是inline-block与block还是有些区别的，不过设置这两个任意一个后就可以对内联元素设置宽高之类的了。

特别的通过float后的元素display会更改为block，这一点尤其重要。

__转换__

*	块级元素默认display:block;行内非替换元素(a,span)默认display:inline;行内替换元素(inpput)默认display:inline-block;
* display:none; 不显示该元素，也不会保留钙元素原先占用的文档流位置。
* display:block;转化为块级元素。
* display:inline;转化为行内元素。
* display:inline-block;转化为行内块级元素。
* float：把行内元素设置完float:left/right后，该行内元素的display属性被赋予block值，且拥有浮动特性。
* position：把行内元素设置为position:absolute/fixed后，都会使原先的行内元素变为块级元素。

PS:	*设置float和positon会有其他的副作用* 
	

>__扩展__：
>
>从元素本身特点来讲，可以分为替换和不可替换元素。
>
>a)替换元素：浏览器根据元素的标签和属性，来决定元素的具体显示内容。例如浏览器会根据img标签的src属性的值来获取图片信心并显示出来，而如果查看html代码，则看不到图片的实际内容；又比如input标签的type属性来确定显示的是输入框还是单选按钮等。在(X)html中的img、input、textarea、select都是替换元素。这些元素往往没有实际内容，即是一个空元素。
>
>b)不可替换元素：大多数元素都是不可替换元素，其内容直接表现给用户端(浏览器).
>
>在css2.1中元素增加了另一种分类方式：块级元素(block-level)和行内元素(inline-level，也译为"内联"元素)

至于空元素，通过上面的阅读，相信不难理解：br、hr、img这些不需要闭合标签的都应该成为空元素.
