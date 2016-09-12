1. img标签的width和height属性值单位为`px`，如果设置了其他非px单位，则相当于parseInt(width | height) + "px"



2. img标签设置宽高属性的一个，则另外一个会按照比例自动赋值



3. 如果明确地知道img的大小，则最好设置上width和height，以减少重绘



4. `new Image()`和`document.createElement('img')`两者没什么区别！！！



5. 如果一张图已经下载好了，通过 `new Image()`和`document.createElement('img')`新创建了一个img Node，src为已经下载好了的图片，则这个图片不会再次下载！！！



6. 判断img Node是否borken



```javascript
/*
 获取broken的图片
   注意必须写在load回调中，不然的话
   在网速慢 + 图片大的情况下，会导致某些大图也计入broken
   
*/

window.addEventListener('load', function(){
	
      var imgs = getByTag('img'), brokens = [], i = 0, img;
      
      while( img = imgs[i++] ){
      	// 在网速慢，图片大时，大图片未加载出来时
      	// 其 img.naturalWidth === 0 && img.naturalHeight === 0 
        if( !img.complete || ( img.naturalWidth === 0 && img.naturalHeight === 0 ) ){
          brokens.push(img);
        }
      }
	
      console.log('加载错误的图片有：', brokens);
	
}, false);
```