### 1. `this`只能是**引用类型**不能是基本类型

如果显示地通过`bind`,`call`,`apply`绑定的`this`是基本类型的话，js引擎会自动包装成相应的对象类型（当然，null和undefined除外）

```javascript

function t(){

   console.log(this.length); 
   
   console.log(this); 

}

var nt = t.bind('abc');

nt();// 3
     // String {0: "a", 1: "b", 2: "c", length: 3, [[PrimitiveValue]]: "abc"}

t.call("defg"); // 4
                // String {0: "d", 1: "e", 2: "f", 3: "g",length: 4, [[PrimitiveValue]]: "defg"}

```

> 如果通过 obj[object] 来调用一个成员的话，js引擎会调用 ToString(object)，把object指向的对象转成一个字符串

```javascript
var str = new String("aabbcc");
var aabbcc = "我是aabbcc";
window[a]; // 我是aabbcc
```

 