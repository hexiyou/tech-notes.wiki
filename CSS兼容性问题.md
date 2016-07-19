### 1.  IOS8.X下，用CSS3需要写前缀

   在做开发时，写css3属性时，不要忘记写-webkit-前缀

做积分商城时就发现了一个bug，在IOS8.x中，弹窗没有居中

由

transform: translateX(-50%); 

改为

-webkit-transform: translateX(-50%);
-moz-transform: translateX(-50%);
-ms-transform: translateX(-50%);
transform: translateX(-50%);


### 2.  IOS8.X下，有margin折叠的问题


###　3.  IOS8.X下，浮动元素必须设置成display:block