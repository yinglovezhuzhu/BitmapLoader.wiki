## 简介
BitmapLoader是根据Android开发文档中介绍如何高效地展示图片的课程中看到的源码例子bitmapfun修改而来，
详情访问：[Displaying Bitmaps Efficiently](http://developer.android.com/training/displaying-bitmaps/index.html )，
添加许多功能，使用更加方便。
这是一个在Android开发文档中介绍如何高效地展示图片的课程中看到的源码例子，
详情访问[android官方开发文档链接](http://developer.android.com/training/displaying-bitmaps/index.html)，这是一个非常不错的bitmap内存管理的例子，但也存在一些缺点，
所以在整合到自己项目的时候，需要进行一些修改，本作者根据自己应用的需要做了点小修改。

***
## [功能介绍](https://github.com/yinglovezhuzhu/bitmapfun/wiki/%E5%8A%9F%E8%83%BD%E7%AE%80%E4%BB%8B)
bitmapfun的使用非常简单，功能也是相对比较单一的，官方提供的只是核心代码，所以可以根据需要修改，作者进行部分修改后，添加了部分功能。bitmapfun目前有以下功能（包含但不限于）：
* **[内部工具类](https://github.com/yinglovezhuzhu/bitmapfun/wiki/%E5%B7%A5%E5%85%B7%E7%B1%BB%E4%BB%8B%E7%BB%8D#%E5%B7%A5%E5%85%B7%E7%B1%BB%E5%8A%9F%E8%83%BD)**
* **[缓存管理](https://github.com/yinglovezhuzhu/bitmapfun/wiki/%E7%BC%93%E5%AD%98%E7%AE%A1%E7%90%86%E5%8A%9F%E8%83%BD%E4%BB%8B%E7%BB%8D#%E7%BC%93%E5%AD%98%E7%AE%A1%E7%90%86)**
* **[图片加载](https://github.com/yinglovezhuzhu/bitmapfun/wiki/%E5%9B%BE%E7%89%87%E5%8A%A0%E8%BD%BD%E5%8A%9F%E8%83%BD%E4%BB%8B%E7%BB%8D#%E5%9B%BE%E7%89%87%E5%8A%A0%E8%BD%BD)**


***
## 常见问题及解决方案
* **[常见问题列表](https://github.com/yinglovezhuzhu/bitmapfun/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E5%8F%8A%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)**
* **[RejectedExecutionException问题](https://github.com/yinglovezhuzhu/bitmapfun/wiki/RejectedExecutionException%E9%97%AE%E9%A2%98)**
* **[PNG图片黑底问题](https://github.com/yinglovezhuzhu/bitmapfun/wiki/PNG%E5%9B%BE%E7%89%87%E9%BB%91%E5%BA%95%E9%97%AE%E9%A2%98)**



***
#### <font color="FF0000">特别说明：由于代码在不断的完善当中，所以文档中的部分链接指向的位置可能出现错误，请以相应的介绍名称为准。</font>