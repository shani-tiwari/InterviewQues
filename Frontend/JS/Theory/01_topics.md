
## Topics:
1. Throttling
2. Debouncing
3. Common JavaScript errors
4. Temporal Dead Zone
5. Pop-up boxes

------------------------------



* **Throttling:** Limits a function to run *at most once* in a specified time interval - use setTimeout + Date.now()/flag/timestamp
    - e.g. scroll, resize, or button click event handler

* **Debouncing:** Delays a function until the user *stops triggering* it. - use setTimeout
    - e.g. input field search suggestions 


* **Common JavaScript errors:**
    - SyntaxError – Invalid JavaScript syntax.
    - ReferenceError – Variable is not defined.
    - TypeError – Operation performed on the wrong data type.
    - RangeError – Value is outside the range.


* **Temporal Dead Zone (TDZ)** - time between entering a block and declaring a let or const variable, where the variable exists but cannot be accessed.
    - let/const are hoisted (memory is reserved), but they cannot be used until the execution reaches their declaration line.

    Example: 
```js
console.log(a); // ❌ ReferenceError: Cannot access 'a' before initialization

let a = 10;

console.log(a); // ✅ 10

--------------

* Interview Tip
✅ function foo() {} → Fully hoisted, callable before declaration.
✅ var foo = function() {} → Fully hoisted, callable before declaration. (var is not in TDZ)
❌ const foo = () => {} → In TDZ until its declaration line is executed, Calling it before the declaration hits the TDZ.
❌ let foo = function() {} → Also in TDZ until its declaration line is executed.

--------------


* + operator tries to convert  into strings
console.log([] + []);  // [].toString() - "" 
console.log({} + {});  // {}.toString() -> "[object Object]" 


* **Pop-up boxes**
    - alert()
        - Displays an alert dialog with a specified message, and an OK button.
        - It returns undefined
    - confirm()
        - Displays a dialog box with a specified message, and an OK/Cancel button.
        - Returns true if the user clicks OK and false otherwise
    - prompt()
        - Displays a prompt dialog that requests for user input.
    - Returns the text value entered by the user, or null if the user cancels.

    let u = {user: 1}
    console.log