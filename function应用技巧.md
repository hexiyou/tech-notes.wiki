### 一、new function的用法

1.**用法一**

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



2. **用法二**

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

### 二、构造函数中return

1. **构造函数return基本类型的值**

```javascript

function Person(){

   var a = 2;
  
   this.a = a;

   return a;
  
}

var p = new Person();

console.dir(p); // 此时p的值并不是2，而是一个有一个属性a其值为2的对象

```


2. **构造函数return Object类型的值**



```javascript

function Person(){
 
    var a = 2

    return {
      
       name:"李彦峰",
       a : a
  
    }

}
var p = new Person();

console.dir(p); // 此时p为一个对象 {name:"李彦峰",a:2}

```

**结论：**

1. 在构造器中```return```，如果是基本类型的值，那么使用```new```操作符将会按照预期，返回一个对象，就相当于构造函数中的```return```语句不存在一样

2. 在构造器中如果```return```的是一个Object类型（function/基本类型的包装类型/Object类型），那么```new```操作符就相当于不存在一样，也就是说，js引擎会把```return```出去的引用值作为变量，而不会把```new```出来的新对象的引用赋值给相应的变量。。


