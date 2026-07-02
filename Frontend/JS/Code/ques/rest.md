* **Rest parameters** - `...` operator allows to pass infinite no. of arguments as an array
- always last parameter in fuction defination
 
```js 
function arr(...rest){
    console.log(typeof rest);    // object
    console.log( rest);          // [1, 2, 3]
    console.log( rest[1]);       // 2
}
arr(1, 2, 3)



