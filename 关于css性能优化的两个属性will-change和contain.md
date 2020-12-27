## will-change和contain

> 一开始知道`will-change`和`contain`我很迷茫，总觉得两个差不多，都是用来优化页面的渲染性。搞不懂两个的区别。关于这两个属性的具体介绍以及原理有很多文章可以参考。这里不做介绍。主要总结一下他们的区别，以便于具体场景具体使用。

`will-change`的作用，主要是跳过来渲染流程中的**布局（layout）、重绘**，并且使用GPU来合成图层，大大提高来渲染效率。因为跳过来重绘所以，`will-change`属性主要针对的动画为一下几种：

  1. 几何变换，图层的大小，位置等等。
  2. 透明度变换
  3. 阴影

`contain`的主要作用是隔离，提前告知浏览器，这一部分内容的变化不会影响页面其他元素，就只需要重新绘制这一部分内容就好，避免了重新渲染整个页面，浪费不必要的性能。

## 一些关于will-change和contain的介绍文章
> `will-change`: 
  
  [分层和合成机制：为什么 CSS 动画比 JavaScript 高效？](https://www.cnblogs.com/bala/p/13746124.html)
  [CSS页面渲染优化属性will-change](https://www.cnblogs.com/xiaohuochai/p/6321790.html)

> `contain`

  [content-visibility: 一个可以提高渲染性能的css属性](https://segmentfault.com/a/1190000023678449)
  [CSS性能优化新属性 contain 的语法、作用及使用场景](https://www.webhek.com/post/css-contain-property.html)

> 关于这两个属性的文章有很多，可以自行搜索学习