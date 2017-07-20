### 一、例子
例如下列HTML文档：
```html
<html>
<head>
<title>笔记</title>
</head>
<body>
 <p>查看更多笔记，请到<a href="../hammers.html">hammers</a></p>
</body>
</html>
```
是资源：
`http://www.joes-hardware.com/tools.html`
的html文档

web客户端（通常是浏览器），可以理解这种`../hammers.html`URL的快捷方式，这种快捷方式叫做`相对链接`或`相对URL`，`相对URL`只是URL的片段或一小部分。处理URL的应用程序，比如浏览器，要能够在相对和绝对URL之间进行转换。

### 二、基础URL

基础URL为`http://www.joes-hardware.com/tools.html`，以这个URL作为基础，可以推导出`相对URL`缺失的部分，比如可以推导出：

1. 协议为 http
2. host为 www.joes-hardware.com
3. port为80
4. path为hammers.html

所以推导得出的`相对URL`对应的绝对`URL`为`http://www.joes-hardware.com/hammers.html`

### 三、基础URL的确定

`相对URL`转换为`绝对URL`的第一步就是找到基础URL。基础URL是作为`相对URL`的参考点使用的。可以来自一下几个不同的地方。

- 在资源中显示提供
> 有些资源会显示地指定基础URL。比如，HTML文档中可能会包含一个定义了基础URL的HTML标记`<base>`标签，通过他来转换改HTML文档中的所有`相对URL`。相对比较不常见。

- 封装资源的基础URL
> 如果在一个没有显示指定基础URL的资源中发现了一个`相对URL`，如**例子**中所示，可以将它所属资源的URL作为基础，即把`http://www.joes-hardware.com/tools.html`作为基础。以这种方式确定的基础URL占了**95%**以上。

- 没有基础URL
> 在某些情况下，没有基础URL（啥情况？反正我是没遇到过）。这通常意味着你有一个绝对URL，但有时可能只是一个不完整或损坏了的URL。