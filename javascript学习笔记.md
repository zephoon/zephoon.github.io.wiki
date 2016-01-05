@(javascript)[javascript][学习笔记]


`!!`
----
`undefined` and `null`  is not equral to `false`, so it have to use `!` to force `undefined` and `null` to a boolean type `false`. And it can use the second `!` to get the reverse boolean type value.
```
//input
var obj = {
    bar: 1,
    foo: 2,
    baz: 3
};
obj.bar = !!undefined;
obj.foo = !!null;
delete obj.baz;
console.log('--------');
for(var i in obj) {
    if (obj.hasOwnProperty(i)) {
        console.log(i, '' + obj[i]);
    }
}
```

```
//output
"--------"
"bar"
"false"
"foo"
"false"
```


`prototpye`原型继承
----
```
function Foo(){
  this.value = 42;
}
Foo.prototype = {
  method: function(){}
};
function Bar(){}
//设置Bar的prototype属性为Foo的实例对象
Bar.prototype = new Foo();
Bar.prototype = 'hello world';
//修正Bar.prototype.constructor为Bar本身
Bar.prototype.constructor = Bar;
var test = new Bar();// 创建Bar的一个新实例
// 原型链
test [Bar的实例]
    Bar.prototype [Foo的实例] 
        { foo: 'Hello World' }
        Foo.prototype
            {method: ...};
            Object.prototype
                {toString: ... /* etc. */};
```

`each` `map`
----
*  `each`返回的是原来的数组，并不会新创建一个数组。
* `map`方法会返回一个新的数组。如果在没有必要的情况下使用map，则有可能造成内存浪费。

`解析(hoisted)` **赋值**

* 代码运行前：`解析(hoisted)` 
```
foo(); // 正常运行，因为foo在代码运行前已经被创建
function foo() {}
var bar;
```
* 代码运行时：**赋值**
```
foo = function() {};
//---------------
baz; // 'undefined'
baz(); // 出错：TypeError
var baz = function() {};
```

**全局对象**
----
*全局对象* 浏览器环境中就是`window`对象。

`this`
----
晚绑定特性
```
function Foo() {}
Foo.prototype.method = function() {};
 
function Bar() {}
Bar.prototype = Foo.prototype;
 
new Bar().method();
```
当 `method` 被调用时，`this` 将会指向 `Bar` 的实例对象。


闭包和引用
-----
闭包是 JavaScript 一个非常重要的特性，这意味着当前作用域总是能够访问外部作用域中的变量。 因为 函数 是 JavaScript 中唯一拥有自身作用域的结构，因此闭包的创建依赖于函数
```
function Counter(start){
  var count = start;
  return {
    increment:function(){
      count++;
    },
    get:function(){
      return count;
    }
  }
}

var foo = Counter(4);
foo.increment();
foo.get();
console.log(foo.get());
```

循环中的闭包
----

**匿名函数**
```
for(var i = 0; i < 10; i++){
    setTimeout(function(){
      console.log(i);
    },1000);
}
```
当 `console.log` 被调用的时候，匿名函数保持对外部变量 `i`的引用，此时 `for`循环已经结束， `i`的值被修改成了 10.


**匿名包裹器**
```
for(var i = 0; i < 10; i++){
  (function(e){
    setTimeout(function(){
      console.log(e);
    },1000);
  })(i);
}
```
外部的匿名函数会立即执行，并把 `i` 作为它的参数，此时函数内 `e` 变量就拥有了` i `的一个拷贝。
当传递给 `setTimeout`的匿名函数执行时，它就拥有了对 `e` 的引用，而这个值是不会被循环改变的。

