1. window比较 

```javascript
   window == window.window // true

   window == window.self // true

   window === window.window // false

   window === window.self // false

```

> 与标准的区别：在标准下，4个test都返回true
