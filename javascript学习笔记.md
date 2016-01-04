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
