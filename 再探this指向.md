### 第一个例子
```javascript

  var property = "window property";
  function test(){
    this.property = "test object property";
  }
  test.property = "test function property";
  var fn = test.fn = test.property.fn = function(){
      alert(this.property);
  }
  fn(); // window property
  test.fn(); // test function property
  var t = new test();
  alert(t.property); // test object property

```

### 第二个例子

```javascript

 var property = "window property";

 var obj = {
   property:"obj property",
   sayProperty:function(){
     alert(this.property);
   }
 }

 obj.sayProperty(); // obj property

 var fn = obj.sayProperty;

 fn();  // window property

 (obj.sayProperty)(); // obj property
```
