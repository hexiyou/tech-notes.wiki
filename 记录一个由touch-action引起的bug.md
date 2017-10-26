在话题分享相关的页面，发现一个问题，这些页面在微信中是无法滚动的。

代码如下：

```css
html {
  font-size: 100px;
  -ms-touch-action: none;
  touch-action: none
}
```
最后发现是`touch-action`的问题，把这两行代码注释掉即可

在ios下或安卓chrome下，是无此问题的，在微信webview和安卓百度webview中却有这个问题。。。

https://developer.mozilla.org/zh-CN/docs/Web/CSS/touch-action