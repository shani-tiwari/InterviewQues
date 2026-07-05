**Topics:**
1. Infinite Curruing
2. Deep/Shallow Copy

--------------------------------


## Infinite Currying (Keep returning functions)

- A function that can be called unlimited times, collecting values, until a final empty call `()` returns the result.

### Example

```js
function sum(a) {
  return function (b) {
    if (b === undefined) return a; // Termination condition
    return sum(a + b);
  };
}

console.log(sum(1)(2)(3)(4)()); // 10
```


### How does `a` keep all the previous sum?
- Each function call creates a **new closure**.

```
sum(1)        → a = 1
sum(1)(2)     → sum(3)  → a = 3
sum(3)(3)     → sum(6)  → a = 6
sum(6)(4)     → sum(10) → a = 10
```

- The previous value isn't modified; a **new function** is returned each time with the updated `a`.

---

### Why does `()` stop it?

```js
sum(1)(2)(3)()
```

The last call passes **no argument**, so:

```js
b === undefined
```

becomes `true`, and the function returns `a` instead of another function.

---

### What if `()` is never called?

```js
sum(1)(2)(3)
```

It returns **another function**, not the final result.

---

### What about `sum(1)(2)(5,6)()`?

In JavaScript, a function with one parameter ignores extra arguments.

```js
sum(1)(2)(5,6)()
```

is treated as

```js
sum(1)(2)(5)()
```

Only `5` is used; `6` is ignored.

---

### Important Points

- ✅ Uses **closures** to remember previous values.
- ✅ Uses **recursion** by calling `sum()` again.
- ✅ Returns a **new function** after every call.
- ✅ Stops only when the termination condition is met (`b === undefined`).
- ✅ Common interview topic for **closures + recursion + currying**.

### Memory Trick

> Every call creates a new closure with an updated total.  
> The final empty call `()` says, **"Stop returning functions and give me the accumulated value."**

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
