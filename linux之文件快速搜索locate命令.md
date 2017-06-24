### 一、基本用法
> locate [options] pattern

locate查找文件比`find`快得多多得多，工作中一些简单快捷的查询应该尽量使用locate，如果locate找不到，则再使用find，locate不是实时的，依赖一个数据库，这个数据库一般是每天一更新，可以使用`updatedb`来更新数据库。

locate后面的pattern如果没有出现通配符，则系统默认在前后加上`*`号，
例如 `locate showd.log` 相当于 `locate '*showd.log*'`，只要出现一个通配符，系统就不加`*`号了，这点儿要注意

locate还可以使用正则表达式，需要加上`-r`选项，具体的看locate的`man page`

### 加引号和不加引号的区别
假设系统中有如下的文件
```base
/home/work/showd.log
/home/work/cmsv2/mysqldump/showd.log
/home/work/view2/app/showd.log
```