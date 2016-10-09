### 1. 如果子项目都设定了宽度，且宽度相加大于父容器的宽度，则设置`flex-grow`不起作用

   例如：
```css
.container {
  background-color: #eceaec;
  width:500px;
  height:400px;
  display:flex;
}
.item:nth-child(1){
  background-color: #6f5499;
  width: 300px;
  flex-grow: 5; // 不起作用，相当于没有设置
}
.item:nth-child(2){
  background-color: #0275d8;
  width: 100px;
  flex-grow: 1; // 不起作用，相当于没有设置
}
.item:nth-child(3){
  background-color: #ce4844;
  width: 101px;
  flex-grow: 1; // 不起作用，相当于没有设置
}
```
这个例子的计算规则如下：

```
容器总宽度：container.width = 500;
item1的宽度：item1.width = 300;
item2的宽度：item2.width = 100;
item3的宽度：item3.width = 101;

则，item的总宽度：item.totalWidth = item1.width + item2.width + item3.width = 501
则 item.totalWidth > container.width
故，flex-grow不再起作用，

则
item1的真实宽度为：300 * 300/501 = 299.401
item2的真实宽度为：100 * 300/501 = 99.800
item3的真实宽度为：101 * 300/501 = 100.788
```
由上面可知，当item宽度只和大于容器宽度时，各个容器的width属性就相当于比例。

### 2. item的尺寸可以用flex-basis来设定

`flex-basis`用来设置item在主轴方向的尺寸，

 如果`flex-direction:row;`，则`flex-basis`相当于`width`

 如果`flex-direction:column;`，则`flex-basis`相当于`height`

 `width`和`height`能用的单位`flex-basis`一样能用。

### 3. 默认值
```
flex-shrink的默认值是1
flex-grow的默认值是0
flex-basis的默认值是auto

flex:1;    -> flex: 1 1 0; -> flex-grow:1; flex-shrink:1; flex-basis:0;
flex:auto; -> flex: 1 1 auto;
flex:none; -> flex: 0 0 auto;

由于flex-shrink的默认值为1，所以当items.totalWidth超过container.width时，并不会超出。
```

### 4. flex-grow、flex-shrink、flex-basis

当items.totalWidth < container.width 时，item's flex-grow按照其值瓜分剩下的空间；

当items.totalWidth > container.width 是，item's flex-shrink按照其值缩小多出的部分，使父容器正好包含所有的items；

flex-basis 如果主轴是水平方向，则其相当于width，若主轴是垂直方向，则其想当于height，

假设主轴是水平方向，

如果同时指定flex-basis和width且值都不是auto，则听flex-basis的；

如果两者同时指定，且有值是auto，则听另一个非auto的值；



