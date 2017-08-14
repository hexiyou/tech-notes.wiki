```javascript
function Parent () {
    this.a = 1
    this.b = [1, 2, this.a]
    this.c = { demo : 5 }
    this.show = function () {
        console.log(this.a, this.b, this.c.demo)
    }
}

function Child () {
    this.a = 2
    this.change = function () {
        this.b.push(this.a)
        this.a = this.b.length
        this.c.demo = this.a++
    }
}

Child.prototype = new Parent()

var parent = new Parent()
var child1 = new Child()
var child2 = new Child()


child1.a = 11
child2.a = 12
parent.show() // 1, [1,2,1], 5 ok
child1.show() // 11, [1,2,1], 5 ok
child2.show() // 12, [1,2,1], 5 ok 
child1.change() // p:b = [1,2,1,11], c1:a = 4, p:c = {demo:4}, c1:a = 5
child2.change() // p:b = [1,2,1,11,12], c1:a = 5, p:c = {demo:5}, c1:a = 6
parent.show() // 1, [1,2,1], 6 
child1.show() // 5, [1,2,1,11,12], 5
child2.show() // 6, [1,2,1,11,12], 5
```