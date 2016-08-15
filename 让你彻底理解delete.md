delete在javascript中太复杂了，与其相关的知识就有：可执行代码类型、执行环境、变量对象、活动对象、eval函数、属性特性等

下面我就系统地梳理一下delete相关的知识，希望你看完这篇文章能够彻底理解delete。


# 1. 什么是delete

  delete是javascript中的一个关键字，同时也跟typeof、void一样是运算符，其返回值为Boolean类型。
  
  它用于  **[从对象中删除一个属性，或从数组中移除一个元素。](https://msdn.microsoft.com/zh-cn/library/2b2z052x(v=vs.94).aspx)**

# 2. 从一个问题看delete
  
  ```javascript

     // 下列代码是直接写在全局下的。GLOBAL_OBJECT为window对象或global对象
     var GLOBAL_OBJECT = this;

     var name = 'liyanfeng';

     delete name; // false

     console.log(name); // liyanfeng

 
     GLOBAL_OBJECT.age = 26;

     delete GLOBAL_OBJECT.age; // true

     console.log(GLOBAL_OBJECT.age); // undefined
     
   
  ```
  上述代码中，name和age都是全局变量，但是为什么name不能被删除，而age能被删除呢？

  

## 2.1 可执行的代码类型

 javascript中，共有3中可执行的代码类型：

 1. 全局代码

 2. 函数代码

 3. eval代码
    





参考：

1. [http://perfectionkills.com/understanding-delete/#theory](http://perfectionkills.com/understanding-delete/#theory)

2. [https://developer.mozilla.org/zh-cn/docs/Web/JavaScript/Reference/Operators/delete](https://developer.mozilla.org/zh-cn/docs/Web/JavaScript/Reference/Operators/delete)

3. [https://msdn.microsoft.com/zh-cn/library/2b2z052x(v=vs.94).aspx](https://msdn.microsoft.com/en-us//library/2b2z052x(v=vs.94).aspx)

4. [http://yanhaijing.com/es5/#171](http://yanhaijing.com/es5/#171)
      