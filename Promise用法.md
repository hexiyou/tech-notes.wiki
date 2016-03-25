
Promise最长使用的场景是：多层嵌套的回调（callback hell 回调地域）

例如：

```javascript

loadImg('1.png',function(){
  
  loadImg('2.png',function(){

       loadImg('3.png',function(){

           console.log('all done...')
       })    

  })

})

// 改成Promise之后

loadImg('1.png').then(loadImg('2.png')).then(loadImg('3.png'));

```


### 1、直接使用

```javascript

var promise = new Promise(function(resolve){
    resolve(42);
 })
 promise.then(function(value){
    console.log(value);
 }).catch(function(error){
    console.error(error);
 })

```

### 2、最常用的使用方法

```javascript


 function test(){
 
    return new Promise(function(resolve,reject){
         
           try{
              
             console.log('test')
             resolve(1)

           }catch(e){

             reject(e)

           }
 
    })
 
 }

 // 第一种写法（推荐）
 test().then(function(val){
    console.log(val);
 }).catch(function(e){
    console.log(e);
 })

 // 第二种写法

 test().then(function(val){
    console.log(val);
 },function(e){
    console.log(e)
 })

```

### 3、多个Promise对象执行完毕


```javascript


function test(){

    return new Promise(function(resolve,reject){
        
        try{

           resolve(1);
       
        }catch(e){
       
           reject(e)
 
        }

   })

}


var promiseArray = [];

for(var i = 0;i<10;i++){

   promiseArray.push(test());
 
}

// 第一种写法 推荐
Promise.all(promiseArray).then(function(val){
   console.log(val); 
}).catch(function(e){
   console.log(e);
})

// 第二种写法

Promise.all(promiseArray).then(function(val){
    
      console.log(val);

},function(e){

      console.log(e);   

})


```

