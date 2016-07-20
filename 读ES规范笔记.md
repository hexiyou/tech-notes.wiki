# 一、作为函数调用 Function 构造器

 > 当将 Function 作为函数来调用，而不是作为构造器，它会创建并初始化一个新函数对象。所以函数调用 Function(…) 与用相同参数的 new Function(…) 表达式创建的对象相同。

 >  Function (p1, p2, … , pn, body)

 >  当以 p1, p2, … , pn, body 作为参数调用 Function 函数（这里的 n 可以是 0，也就是说没有“p”参数，这时还可以不提供 body），采用如下步骤：创建并返回一个新函数对象，它仿佛是用相同参数给标准内置构造器 Function (15.3.2.1). 用一个 new 表达式创建的。

 笔记：由于Function和new Function的结果是完全一样的，所以，可以省略掉new 来创建一个Function对象

# 二、in 操作符

 > 产生式 RelationalExpression : RelationalExpression in ShiftExpression 按照下面的过程执行 :

     1. 令 lref 为解释执行 RelationalExpression 的结果 .
     2. 令 lval 为 GetValue(lref).
     3. 令 rref 为解释执行 ShiftExpression 的结果 .
     4. 令 rval 为 GetValue(rref).
     5. 如果 Type(rval) 不是 Object ，抛出一个 TypeError 异常 .
     6. 返回以参数 ToString(lval). 调用 rval 的 `[[HasProperty]]` 内置方法的结果

关于`[[HasProperty]]`:

这是一个所有对象（native object 和 host object）都要实现的属性

返回一个 Boolean 值，说明对象是否含有给定名称的属性。

笔记：可以看到，关于in操作符，并没有说可遍历属性的事儿，所以，in操作符是不管这个属性可不可遍历，不管这个属性是自有属性还是继承属性，都会被in操作符检索出来

### 测试：

```javascript
function Person(name2){ this.name2 = name2};
function Student(id){ this.id = 123};
var p = new Person('李彦峰');
Object.defineProperty(p,'qq',{value:455322185});// 定义一个不可遍历属性age
Student.prototype = p // Student继承Person的一个实例
var s = new Student;
Object.defineProperty(s,'age',{value:23});// 定义一个不可遍历属性age
"name2" in s; // true
"age" in s; // true
"qq" in s; // true
```

三、ToPrimitive(obj)抽象操作

Object返回该对象的默认值。（调用该对象的内部方法[[DefaultValue]]一樣）。

先计算`obj.valueOf()`，如果结果是原始值，则返回此结果；否则计算`obj.toString()`，如果值是原始值，则返回此结果，否则抛出异常。

注：此处有个例外，即Date类型的对象，它会先调用toString()方法.
