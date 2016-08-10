两者最大的不同在于：赋值undefined的话，属性还存在，还能被for in遍历到，而delete的属性无法被for in遍历到，相当于这个属性从来没有存在过（不然delete叫delete好意思嘛？）。

```javascript

var obj = {a: 1};

for(var attr in obj){
  console.log(attr); // a
}

obj.a = undefined; // or null

for(attr in obj){
  console.log(attr); // a
}

delete obj.a;

for(attr in obj){
  console.log(attr); // nothing!
}

```