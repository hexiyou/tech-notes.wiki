javascript中相等的判断有三种方法：

1. ==
2. ===
3. Object.is

`==`会进行类型转换，`===`不会进行类型转换，`Object.is`也不会进行类型转换。

`Object.is`绝大部分情况的判断结果与`===`相同，但是有两个例外：

1. `-0 === +0`为`true`，但是`Object.is(-0, +0)`为`false`
2. `NaN === NaN`为`false`，但是`Object.is(NaN, NaN)`为`true`


https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Equality_comparisons_and_sameness