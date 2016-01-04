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