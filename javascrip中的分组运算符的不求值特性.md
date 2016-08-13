```javascript
    var GLOBAL_OBJECT = this;
    GLOBAL_OBJECT.name = 'liyanshan';
    var obj = {
        name: 'liyanfeng',
        say: function(){
            alert(this.name);
        }
    }

    console.log(GLOBAL_OBJECT);

    (obj.say)();
    (obj.say || 0)();
```