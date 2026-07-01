1. == vs ===

```js
let x = 0;
let y = '0';
let z = false;
/* == does automatic type conversion/conversion before comparing values, convert them to a common type, and in many cases that ends up being a number. */
console.log(x == y) // true (string coercion -> "0" - 0 -> 0 == 0)
console.log(x == z) // true (boolean coercion -> 0 - false -> 0 == 0)
console.log(y == z) // true (string and boolean coercion -> "0" - false -> 0 == 0)

console.log(x === y) // false (strict equality)
console.log(x === z) // false ("")
console.log(y === z) // false ("")




console.log(null == undefined);  // true  - values is same, false - 0 == null/undefined are false
console.log(null === undefined); // false - types are different, Object === undefined


-----------------------------------

* Null & Undfined
    let a;
    console.log(a); // undefined

    let b = null;
    console.log(b); // null

    Memory trick:

    undefined → Not assigned yet
    null → Intentionally empty