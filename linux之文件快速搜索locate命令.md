### 一、基本用法
> locate [options] pattern

locate查找文件比`find`快得多多得多，工作中一些简单快捷的查询应该尽量使用locate，如果locate找不到，则再使用find，locate不是实时的，依赖一个数据库，这个数据库一般是每天一更新，可以使用`updatedb`来更新数据库。

locate后面的pattern如果没有出现通配符，则系统默认在前后加上`*`号，
例如 `locate showd.log` 相当于 `locate '*showd.log*'`，只要出现一个通配符，系统就不加`*`号了，这点儿要注意

locate还可以使用正则表达式，需要加上`-r`选项，具体的看locate的`man page`

### 二、加引号和不加引号的区别

详见：https://github.com/pod4g/tool/wiki/linux%E4%B9%8B%E5%91%BD%E4%BB%A4%E5%8A%A0%E5%8D%95%E5%BC%95%E5%8F%B7%E5%92%8C%E4%B8%8D%E5%8A%A0%E7%9A%84%E5%8C%BA%E5%88%AB

假设系统中有如下的文件
```base
/home/work/showd.log
/home/work/showdiff.sh
/home/work/cmsv2/mysqldump/showd.log
/home/work/view2/app/showd.dump
/home/work/view2/app/showd.log
/home/work/view2/app/showd.php
/home/work/view2/app/showd.sh
```
我们在`/home/work/`下执行：
```bash
locate show*
```
则只会查找到
```bash
/home/work/showdiff.sh
```
原因是，shell会对`*`号进行处理，把`*`替换为当前目录下的`showdiff.sh`，所以相当于执行`locate showdiff.sh`

接着继续执行：
```bash
locate 'show*'
```
则什么也没有找到，说明是把当前的`*`号，作为通配符了，因为`locate`命令如果没有通配符支持的话，则必须写全路径，例如`locate /home/work/view2/app/showd.sh`，但是这样其实就没有什么用了，我们连路径和文件名都知道，就没必要查找这个文件了
所以要想起作用，就需要前后都加`*`号，即
```bash
locate '*show*'
```
才能列出来所有的含有show的文件。

由于这个原因，执行
```bash
locate show
```
就相当于执行`locate '*show*'`