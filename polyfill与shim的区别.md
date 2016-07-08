>个人理解，如果有误，请留言指正

###polyfill
1. 让api在所有浏览器中行为表现一致，比如ecma5，可以类比normalizes.css；
2. 为旧版浏览器提供标准API

###shim
1. 在新版api或者标准没有正式发布前，模拟实现未来的标准或api,类似于typeScript向静态语言转变方向的实现一样；
2. 同polyfill一样，实现旧版兼容；

shim与polyfill的区别是： polyfill是shim的子集；


----
####参考
[HTML5逸事：一袋“腻子粉”的故事](http://www.ituring.com.cn/article/details/766#)