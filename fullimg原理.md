根据自己的理解，fullimg针对的是ie8以下的浏览器不支持background-size属性而模拟诞生的。

基本思路原理：

当图片的宽高比大于屏幕的宽高比的时候，可以判断出该图片是横向大于纵向。将该图片的高度设为屏幕高度（规则是以较小的一边铺满，这样放到或缩小的倍数不会太离谱），图片宽度的计算方式是：
屏幕宽/屏幕高 < 图片宽/图片高   已知了屏幕宽高，确认了图片高度，则:
>图片宽度 = 屏幕高*屏幕宽高比

当图片宽高比小于屏幕宽高比的时候，可以判断出该图片纵向的。将该图片的宽度设置为屏幕宽度，则图片高度等于：
>图片高度 = 屏幕宽度/屏幕宽高比

代码展示：
```js
function fullImg(obj, childobj, context){
    var oScale = obj.w/obj.h;
    var cScale = childobj.w/childobj.h;
    if( cScale > oScale ){
      var x = Math.ceil(obj.h*cScale);
      $(context).css({ width: x, height: obj.h, marginTop: -obj.h/2, marginLeft: -x/2})
    }else {
      var y = Math.ceil(obj.w/cScale);
      $(context).css({ width: obj.w, height: y, marginTop: -y/2, marginLeft: -obj.w/2})
    }
  }
```