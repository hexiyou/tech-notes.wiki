ES6中可以定义静态方法，但是不能直接定义静态属性。

```javascript

class VideoModel{
 
  // 不能像java一样，直接定义静态属性
  // static client = new OSS({}); // error
  
  // 只能通过get方法来模拟静态属性
  static get client(){
    return new OSS({});
  };

  // 定义静态方法是可以的
  static getClassName(){
    return "VideoModel";
  }
  
  getObject(){

     let client = VideoModel.client;

     // do something...    

  };

}

```