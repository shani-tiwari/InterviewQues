// find occurance
```js
let a = "shaniish"
let obj = {};
[...a].forEach(c => {
    if(obj[c]){
        obj[c]++;
    }else{ // make sure else
        obj[c] = 1;
    }
});

console.log(obj);
```