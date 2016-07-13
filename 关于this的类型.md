`this`只能是**引用类型**不能是基本类型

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