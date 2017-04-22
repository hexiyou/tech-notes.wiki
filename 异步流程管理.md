## 一、 场景描述

 有一个url，存储在一个名为url.file的文件内，内有一行json
 ```javascript
 http://xxx.yyy.com/test.json
 ```
我想要先读取这个文件，然后下载这个url，并parse成一个对象，然后给age属性进行加１操作，然后在写回json.file文件里。

整个流程为：`读 -> 下载 -> 解析 -> 数据操作 -> 写回`

## 二、 上述流程的编程实现

### 1. 最原始的回调方式
```javascript
/**
 点评：这种方式很啰嗦，代码量多，回调嵌套回调，可读性也不好。
 这就是所谓的“回调地域”，好在我们parse的时候，是同步的。
 不然还要在parse的回调中调用write
**/

const read = (file, cb) => {
  fs.readFile(file, 'utf8', (err, url) => {
   if(err){
     console.error(err)
   } else {
     cb(url)
   }
  })
}

const download = (url, cb) => {
  request(url, (err, response, json) => {
     if (!err && response.statusCode === 200) {
        cb(json)
     } else {
        console.error(err)
      }
    }
  })
}

const parse = (json) => {
 const obj = JSON.parse(json)
 obj.age++
 return obj
}

const write = (text, file = './json.file') => {
  fs.writeFile(file, text, 'utf8', (err) => {
    console.error(err)
  })
}

read('./url.file', (url) => {
   download(url, (json) => {
    const obj = parse(json)
    write(JSON.parse(obj))
  })
})


```

### 2. Promise方式

Promise我们使用`bluebird`，为了减少代码我没有使用 `return new Promise` 的方式，而是使用了 `Promise.promisify`的方式，来promise化`readFile/request/writeFile`这三个异步方法

```javascript
/**
 点评：这种方式相对于刀耕火种的回调函数方式就好了很多.
 代码很易读，就跟写文章一样，then这个单词就是*然后*的意思，
 我们可以看到代码的意思是：先读取`url.file`这个文件，然后下载，然后解析，然后写入。
 流程非常清晰，非常有语义化。
 最关键的是，异常处理也变得很方便。
**/

const read = (file) => Promise.promisify(fs.readFile)(file, 'utf8')
const download = (url) =>  Promise.promisify(request)(url)

const parse = (json) => {
 const obj = JSON.parse(json)
 obj.age++
 return obj
}

const write = (text, file = './json.file') => Promise.promisify(fs.writeFile)(file, text, 'utf8')

read('./url.file')
 .then(download)
 .then(parse)
 .then(write)
 .catch(e => console.error(e))


```






