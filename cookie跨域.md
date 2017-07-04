### 1. 不同path的cookie是不能共享的
例如一条cookie信息：

| name   | value   | domain     | path   |expire |
|--------|---------|------------|--------|-------|
| token  | table   |z.diaox2.com|/cms/v2 |session|

默认情况下,在同一个目录下文件可以调用

即`/cms/v3`可以共享这个cookie，但是`/cms/`就无法共享该cookie

想要一个域名下的所有子目录都可以共享cookie

解决办法为：path设置为`/`即可

1. http://www.css88.com/archives/4637
2. http://www.cnblogs.com/sueris/p/5674169.html

### 2. localhost和127.0.0.1的cookie也是跨域的