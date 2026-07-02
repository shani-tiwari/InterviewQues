## JSX
- Use className instead of class.
- Use htmlFor instead of for.
- Must return one parent element.



Q. Is JSX HTML?
→ ❌ No. It's JavaScript syntax that looks like HTML.

Q. Is JSX mandatory?
→ ❌ No. You can use React.createElement(), but JSX is much easier.

Q. Can JSX have JavaScript?
→ ✅ Yes, inside {}.

Q. Does the browser understand JSX?
→ ❌ No. It is transpiled (by Babel or the React compiler) into JavaScript before it runs.

Q. Can JSX return multiple elements?
→ ✅ Yes, but they must be wrapped in one parent element or a React Fragment (<>...</>).



Memory Trick
JSX = HTML-like syntax inside JavaScript.
React doesn't run JSX directly—it converts it to JavaScript.