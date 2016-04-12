这两种技术都是使用按需加载的模块化的思想来开发项目，让我可以按照node的require模块的方法写前端代码。。
两者用法、思想相差不大

1.webpack的安装及使用方法

  安装webpack：
 ``` npm install -g webpack ```

  安装好之后，写一个index.js文件在内部写入：

  ```javascript
    var $ = require('./jquery');
    var echarts = require('./echarts');
  ```

  写好之后编译：

  ```
   webpack index.js bundle.js

  ```

  在页面引入的是```bundle.js```
  
  ```html
   <script type="text/javascript" src="js/bundle.js"></script>
  ```

2.browserify的安装及使用方法

 安装browserify：

 ```npm install -g browserify```

 安装好之后，写一个index.js文件在内部写入：

 ```javascript
   
    var $ = require('./jquery');

    var echarts = require('./echarts');

  ```

 写好之后编译：
 
 ```
 
 browserify index.js > bundle.js

```

  在页面引入的是```bundle.js```
  
  ```html
   <script type="text/javascript" src="js/bundle.js"></script>
  ```



### 两者共同部分：现有一个文件 ```test.js```

test.js：

```javascript

module.exports = function(n){
    console.log( n || "hello");
}

```

引入：

```javascript

var $ = require('./jquery');
var echarts = require('./echarts');
var sayHello = require('./test');
sayHello(); // hello
sayHello('李彦峰');// 李彦峰

```



### 两者之间的编译命令稍有区别，其他用法完全一样！！

下一步学习怎么和```grunt```或```gulp```结合起来，监控文件变化，自动实现编译！！
