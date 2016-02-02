# Part1:

Size：Size is the combined size of the response headers (usually a few hundred bytes) plus the response body, as delivered by the server；

Size = 响应头（大小通常为几百byte）+ 响应体；**size是真正走网络的大小。**

Content：Content is the size of the resource's decoded content

Content是资源在硬盘上的真实大小。

大多数情况下服务器一般会启用`GZIP`压缩，所以有`size < content`

但若是图片或font字体，那么`GZIP`压缩不起作用，此时有`size = content + response header`，所以有`size > content`，可以认为`size - content`等于`response header`

:100: 

***

# Part 2

Time：Time is total duration, from the start of the request to the receipt of the final byte in the response

Time是一个资源从`开始发送请求`到接受到该资源的`最后一个byte`时的总用时

Latency：Latency is the time to load the first byte in the response

Latency是一个资源从`开始发送请求`到接收到该资源的`第一个byte`时的总用时

所以，`Latency < Time` 永远成立，我认为`Time - Latency`的差值可做作为`资源下载`的时间。

Timeline中有两条垂直线，一条蓝色的线是`DOMContentLoaded`事件触发的时间点，一条红色的线是`load`事件触发的时间点

关于Timeline中时间的计算：
![](http://ww2.sinaimg.cn/mw1024/6fd55a97jw1f0l1r74sjjj21kw0d5djb.jpg)