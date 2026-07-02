**Topics:**
1. Infinite Curruing
2. Deep/Shallow Copy
--------------------------------

* Infinite Currying(Keep returning functions)
    - A function that can be called unlimited times, collecting values, until a final empty call () returns the result.

- Example:
    ```js
    function sum(a) {
        return function (b) {
            if (b === undefined) return a;
            return sum(a + b);
        };
    }

console.log(sum(1)(2)(3)(4)()); // 10

- ✅ Uses closures to remember previous values.
- ✅ Returns another function after every call.
- ✅ Stops only when a terminating condition is met (here: () with no argument).
- ✅ Common interview topic to test closures + recursion + currying.

------------------------------------------------------------------------------------

## Shallow Copy
- Copies only the **first level**. Nested objects/arrays still share the same reference.

```js
const obj1 = {
  name: "Shani",
  address: { city: "Delhi" }
};

const obj2 = { ...obj1 };

obj2.address.city = "Mumbai";

console.log(obj1.address.city); // Mumbai ❌
```

------------------------

## Deep Copy
- Copies **all levels**, including nested objects/arrays. Changes don't affect the original.

```js
const obj2 = structuredClone(obj1);

obj2.address.city = "Mumbai";

console.log(obj1.address.city); // Delhi ✅
```

------------------------

## Interview Q&A

### 1. Difference?

* **Shallow:** Copies first level only.
* **Deep:** Copies everything recursively.

---

### 2. Spread operator (`...`) creates? ---> ✅ **Shallow copy**

---

### 3. `Object.assign()` creates? ---> ✅ **Shallow copy**

---

### 4. Modern way to deep copy? ---> ✅ `structuredClone()`

---

### 5. Why not `JSON.parse(JSON.stringify(obj))`?

- Removes functions.
- Loses `Date`, `Map`, `Set`, `undefined`, etc.
- `structuredClone()` is preferred.

---

### 6. When use deep copy?

When you want to modify nested data **without changing the original object**.

---

### Memory Trick

* **Shallow = Shared nested references**
* **Deep = Completely independent copy**
