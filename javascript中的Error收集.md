## javascript中未捕获的error会阻止掉js代码继续往下执行

### 1. SyntaxError 语法错误。

  ```javascript
  var a = { var b = 2; } // SyntaxError

  var a； // SyntaxError 后面是中文分号

  var json = "{'name':'liyanfeng'}";
  
  var obj = JSON.parse(json); // SyntaxError: Unexpected token ' in JSON at position 1(…)
 ```

### 2. TypeError 类型错误。
    
   常发生在访问一个对象不存在的方法或在null/undefined上调用属性和方法（类似于java中的NullPointerException）。
  
   ```javascript
   var obj = {};
   obj.map(); // TypeError: a.map is not a function(…)

   var d;
   d.length; // TypeError: Cannot read property 'length' of undefined
   ```

### 3. ReferenceError 引用错误。

   常发生在把一个未声明的变量赋值给另外一个变量

   ```javascript
  var a = undefinedVariable; // ReferenceError: undefinedVariable is not defined(…)
```



