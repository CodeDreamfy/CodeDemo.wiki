做node，你要搞清楚的问题是。

1、这个是服务端，服务端是作为服务的，稳定是第一要素，不能随随便便重启。

forever pm2就是为了维护服务器的不间断，一旦出现异常，自动重启服务，这个是在线上环境用的。不要混淆
nodemon supervisor这种东西，重启是没有选择的，也就是会清除掉以往的所有状态。如果仅仅是模板编译为什么不用热启动。
很多后端也是是不允许这样的，比如爬虫、比如底层稍微重一点的服务。
这种情况下，手动可控的重启，比无脑重启要来的好得多。    

2、重启是会清除状态，如果仅仅是模板，那么没有什么状态。

如果要不清楚状态，最好的方案是热替换。(所以java里面也有热替换，甚至线上服务器上也用热替换，因为不会中断服务)。

什么是热加载/热替换，为什么要用热加载？

用webpack-dev-server打包后的文件是放在内存的，你可以在浏览器输入localhost：8080/webpack-dev-server下看到那个打包后的文件，注意这里后面没有/。有/是运行打包后的文件，即整个程序。要看到物理存在的文件，用webpack命令

https://stephenzhao.github.io/webpack-cn/docs/hot-module-replacement-with-webpack.html

https://lihuanghe.github.io/2016/05/30/webpack-source-analyse.html