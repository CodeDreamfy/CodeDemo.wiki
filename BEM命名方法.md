> BEM：Block、Element、Modifier

### 基本命名规则：

是Block元素需要加上.block
是什么Element需要加上 .block__elemName
是Element的相关特性需要加上 .block__elemName-mod

仅使用类名，没有标签或id，对页面上其他模块没有依赖性

修饰符是额外类名，它添加到块/元素 Dom节点，仅将修饰符添加到他们修饰的块元素上，保留原始类

#### 命名规则遵循以下模式：
```css
.block {}
.block__element {}
.block--modifier {}
```
* .block 表示抽象或组件的较高级别。
* .block__element代表一个后代，.block它有助于形成.block 一个整体。
* .block--modifier表示不同的状态或版本.block
双重下划线的原因是，块本身可以用连字符
例如：
```css
.site-search {} /* Block */
.site-search__field {} /* Element */
.site-search--full {} /* Modifier */
```

#### 注意： 

当你使用BEM时，重要的是要记住，你不需要使用它的一切

BEM的最难的部分之一是决定何时启动和停止范围，何时使用（或不使用）


###links

[获取头部BEM语法](https://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)
[cssguidelin](http://cssguidelin.es/#bem-like-naming)
[bem-methodology](https://www.smashingmagazine.com/2014/07/bem-methodology-for-small-projects/)