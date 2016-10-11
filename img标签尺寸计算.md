img的尺寸计算，我向来是不太清楚的，这次写一个例子，囊括所有的情况，通过这个例子来看img标签的尺寸计算规则。

由于下面的例子很长，这里提前贴出结论：

1. 图片没有通过任何方式指定宽度和高度，则其宽度和高度为`naturalWidth`和`naturalHeight`，图片并不会被拉伸；
2. 图片**只通过**一个尺寸属性指定了一个尺寸，则另外一个尺寸根据当前指定的尺寸按照比例来计算，图片并不不会被拉伸；
3. 图片**只通过**css指定了一个样式，则另外一个尺寸根据当前指定的尺寸按照比例来计算，图片并不会被拉伸；
4. 如果**同时**指定了`width`属性和`style.width`，则图片宽度由`style.width`决定，高度的计算遵循`2`和`3`，图片并不会被拉伸；
5. 如果**同时**指定了`height`属性和`style.height`，则图片高度由`style.height`决定，宽度的计算遵循`2`和`3`，图片并不会被拉伸；
6. 如果指定了`width`属性和`style.height`，则图片的宽度为`width`，高度为`style.height`；
7. 如果指定了`height`属性和`style.width`，则图片的宽度为`style.width`，高度为`height`；
8. 如果**同时**指定了`width`、`height`、`style.width`、`style.height`，则图片的宽高由`style.width`和`style.height`决定；

**一句话总结：浏览器会尽量保持图片不被拉伸，同时优先使用通过`css`指定的样式，没有则用`width`和`height`属性作为保险**


***

> 2016-10-11更新

  [flexbox布局](flexbox布局)会对图片尺寸进行影响

下面是例子：
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>测试img标签的尺寸计算规则</title>
</head>
<body>
    <p>测试img标签的尺寸计算规则</p>
    <ol>
        <li>什么尺寸也不指定</li>
        <li>指定width属性</li>
        <li>指定height属性</li>
        <li>指定width和height属性</li>
        <li>指定width属性和style.width</li>
        <li>指定height属性和style.height</li>
        <li>指定width属性和style.height</li>
        <li>指定height属性和style.width</li>
        <li>指定width和height属性style.width和style.height</li>
        <li>指定style.width</li>
        <li>指定style.height</li>
        <li>指定style.width和style.height</li>
    </ol>
    <h1>
        naturalWidth:640px;
        <br>naturalHeight:416px;</h1>
    <h2>1. 什么尺寸也不指定</h2>
    <p>
        width:640px;
        <br>height:416px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg">
    <h2>2. 指定width属性，值为320</h2>
    <p>
        width:320px;
        <br>height:208px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg" width="320">
    <h2>3. 指定height属性，值为208</h2>
    <p>
        width:320px;
        <br>height:208px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg" height="208">
    <h2>4. 指定width和height属性，值为300和100</h2>
    <p>
        width:300px;
        <br>height:100px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg" width="300" height="100">

    <h2>5. 指定width和style.width属性，值为180和320</h2>
    <p>
        width:320px;
        <br>height:208px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg" width="180" style="width:320px;">

    <h2>6. 指定height和style.height属性，值为104和208</h2>
    <p>
        width:320px;
        <br>height:208px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg" height="104" style="height:208px;">

    <h2>7. 指定width属性和style.height，值为100和200</h2>
    <p>
        width:100px;
        <br>height:200px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg" width="100" style="height:200px;">

    <h2>8. 指定height属性和style.width，值为100和200</h2>
    <p>
        width:200px;
        <br>height:100px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg" height="100" style="width:200px;">

    <h2>
        9. 指定width和height属性style.width和style.height值分别是160、104、320、208
    </h2>
    <p>
        width:320px;
        <br>height:208px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg" width="160" height="104" style="width:320px;height:208px;">

    <h2>10. 指定style.width，值是320</h2>
    <p>
        width:320px;
        <br>height:208px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg" style="width:320px;">

    <h2>11. 指定style.height，值是208</h2>
    <p>
        width:320px;
        <br>height:208px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg" style="width:208px;">

    <h2>12. 指定style.width和style.height值是300和100</h2>
    <p>
        width:300px;
        <br>height:100px;</p>
    <img src="http://a.diaox2.com/cms/sites/default/files/20160923/zk/6401.jpg" style="width:300px;height:100px"></body>
</html>
```