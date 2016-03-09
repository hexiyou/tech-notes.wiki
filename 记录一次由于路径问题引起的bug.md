* 线上地址：[http://www.diaox2.com/category/100003.html](http://www.diaox2.com/category/100003.html)

* 线上的图片资源地址：[http://www.diaox2.com/images/](http://www.diaox2.com/images/)

* 线上的JS资源地址：[http://www.diaox2.com/js/](http://www.diaox2.com/js/)

* 测试地址：[http://z.diaox2.com/pc/category/10003.html](http://z.diaox2.com/pc/category/10003.html)

* 测试的图片资源地址：[http://z.diaox2.com/pc/images/](http://z.diaox2.com/pc/images/)

* 测试的JS资源地址：[http://z.diaox2.com/pc/js/](http://z.diaox2.com/pc/js/)

BUG描述：每个页面都有一个“回到顶部”的组件，所以我写在了jquery里，该组件需要用到图片资源，在jquery里是这样写的：
```javascript

 dom.style.cssText = "background:url(../images/bottombar.png) 0 -142px;";  

```

* 在线上地址时：计算出来 ```http://www.diaox2.com/images/bottombar.png```
* 在测试地址时：计算出来 ```http://z.diaox2.com/images/bottombar.png```与真实的测试地址的图片资源是不对应的。

所以可以看到由于测试地址跟线上地址的目录不是对应的，会导致在线上没问题的路径，在测试地址就会出问题。



