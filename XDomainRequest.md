[微软官方文档](https://msdn.microsoft.com/en-us/library/cc288060(v=VS.85).aspx)

想要成功地使用`XDomainRequest`对象进行跨域，关键点在于要在server端设置`res.header('Access-Control-Allow-Origin','*')`


首先，在`121.42.141.74`中，新建一个`xdr.html`：

```html
<!DOCTYPE html>
<html>
<body>
  <h2>XDomainRequest</h2>
  <input type="text" id="tbURL" value="http://120.27.45.36:3003/error_reciver" style="width: 300px"><br>
  <input type="text" id="tbTO" value="10000"><br>
  <input type="button" onclick="mytest()" value="Get">&nbsp;&nbsp;&nbsp;
    <input type="button" onclick="stopdata()" value="Stop">&nbsp;&nbsp;&nbsp;
    <input type="button" onclick="readdata()" value="Read">
  <br>
  <div id="dResponse"></div>
  <script>
    var xdr;
    function readdata(){
      var dRes = document.getElementById('dResponse');
      dRes.innerText = xdr.responseText;
      alert("Content-type: " + xdr.contentType);
      alert("Length: " + xdr.responseText.length);
    }
    
    function err(){
      alert("XDR onerror");
    }

    function timeo(){
      alert("XDR ontimeout");
    }

    function loadd(){
      alert("XDR onload");
      alert("Got: " + xdr.responseText);
    }

    function progres(){
      alert("XDR onprogress");
      alert("Got: " + xdr.responseText);
    }

    function stopdata(){
      xdr.abort();
    }

    function mytest() {
      var url = document.getElementById('tbURL');
      var timeout = document.getElementById('tbTO');
      if (window.XDomainRequest) {
        xdr = new XDomainRequest();
        if (xdr) {
          xdr.onerror = err;
          xdr.ontimeout = timeo;
          xdr.onprogress = progres;
          xdr.onload = loadd;
          xdr.timeout = tbTO.value;
          xdr.open("get", tbURL.value);
          xdr.send();
        } else {
          alert("Failed to create");
        }
      } else {
        alert("XDR doesn't exist");
      }
    }
  </script>
</body>
</html>
```

然后在`120.27.45.36`中，新建一个`xdr.js`：

```javascript
'use strict';
const express = require('express');
const useragent = require('useragent');
const mysql = require('mysql');
const app = express();
// 使用路由
const router = express.Router();
app.use('/test_xdr', router);

router.get('/', (req, res) => {
  res.header('Access-Control-Allow-Origin','*'); // 这句是重中之重！！！！！
  res.end('hello XDomainRequest');
})
```