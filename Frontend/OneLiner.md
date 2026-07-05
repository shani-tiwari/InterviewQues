* If a function accepts one parameter, it will ignore extra arguments. (02_topics - 68)
    - Ex: function hello(a){console.log(a)} hello(1,2,3) ---> output: 1



* Callback → "Call this function later." 
    ❌ Can lead to Callback Hell

* Promise → "I promise to give you a result later."
    ✅ Avoids callback hell.
    ✅ Supports .then(), .catch(), .finally().
    ✅ Works well with async/await.