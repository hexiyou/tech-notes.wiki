### 一、new function的用法

1. 用法一

> 此种用法的跟使用```{}```的区别是：它比较灵活，可以在内部定义变量、函数等

```javascript

var obj = new function(){

   var a = 1; 
   var b = 2;
   
   this.total = a + b;
   return a + b; // 被忽略
}


```

> 相当于：

```javascript

 var obj = {
   total : 3
 }
```



2. 用法二

> 此种用法就是闭包而已

```javascript

var test = new function(){

   var a = 1;
   var b = 2;

   return function(c){
      return a + b + c;
   }

}

test(3);//6
```

> 相当于：

```javascript

var test = (new function(){

   var a = 1;
   var b = 2;

   return function(c){
      return a + b + c;
   }

})();

test(3);//6

```

### Function.apply.call的用法

```javascript

function log(){

   if(window.console){
         // 第一个参数是apply要执行的函数，第二个参数为context，第三个参数为要执行函数的参数列表
         Function.apply.call(console.log,console,arguments);
         // console.log.apply(console,arguments); // 为什么不这样写？
         // Function.prototype.apply.call(console.log,console,arguments); // 也是可以的。

   }
   
}


```