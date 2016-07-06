在华为P7，安卓6.0下：

发现文章页布局乱掉了，经过排查，是换行有问题，因为以前没有设置过换行，所以换行行为依赖于浏览器的默认实现

加上

```css
body{
  overflow-x:hidden;
  word-break:break-all;
}
```

就好了！