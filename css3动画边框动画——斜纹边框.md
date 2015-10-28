##css3动画边框动画——斜纹边框

----
主要思想是利用背景转换成边框，通过移动背景的position做出一直循环的效果。

###html部分
直接上代码：

	<div class="box animate-border">
    	<img src="images/1.jpg" alt="img1">
 	 </div>
 	 
css关键部分：


	.animate-border {
 		 -webkit-background-image: linear-gradient(45deg,red 25%, transparent 25%, transparent 50%, red 50%, red 75%, transparent 75%, transparent);
  		-moz-background-image: linear-gradient(45deg,red 25%, transparent 25%, transparent 50%, red 50%, red 75%, transparent 75%, transparent);
 		 -ms-background-image: linear-gradient(45deg,red 25%, transparent 25%, transparent 50%, red 50%, red 75%, transparent 75%, transparent);
  		-o-background-image: linear-gradient(45deg,red 25%, transparent 25%, transparent 50%, red 50%, red 75%, transparent 75%, transparent);
  		background-image: linear-gradient(45deg,red 25%, transparent 25%, transparent 50%, red 50%, red 75%, transparent 75%, transparent);
  		background-size: 30px 30px;
  		-webkit-animation: animate .5s linear infinite;
  		-moz-animation: animate .5s linear infinite;
  		animation: animate .5s linear infinite;
}

> 这里使用线性渐变：先让背景倾斜45deg，然后red 0-25%，透明从25%－50%trasparent依此类推。
> 后面的animation主要几个参数分别是：动画名，动画时长，匀速运动，一直重复；

动画部分：

	@-webkit-keyframes animate {
 	 	from { background-position: 0 0;}
  	 	to { background-position: 60px 30px;}
	}
	@-moz-keyframes animate {
  		from { background-position: 0 0;}
  		to { background-position: 60px 30px;}
	}
	@keyframes animate {
  		from { background-position: 0 0;}
  		to { background-position: 60px 30px;}
	}
	
>这里定义了一个keyframes，定义了background-position从哪里开始到哪里结束
