## 1. Real DOM
- ❌ Updating is slower.
- ❌ Often re-renders more than needed.

--------------------

## 2. Virtual DOM

- A lightweight JavaScript copy of the Real DOM used by React.
- ✅ Faster updates.
- ✅ React first updates the Virtual DOM, then updates only the changed parts in the Real DOM.

-------------------

## 3. Reconciliation

- The process where React compares the **old Virtual DOM** with the **new Virtual DOM** to find changes.

### Flow

```text
State changes
      ↓
New Virtual DOM created
      ↓
React compares old vs new (Reconciliation)
      ↓
Finds only the differences (Diffing)
      ↓
Updates only those parts in the Real DOM
```

--------------------


# 1. Why is Virtual DOM faster?
→ Because it updates **only the changed elements**, not the entire page.

# 2. What is Diffing?
→ During the comparison, Finding the differences.

# 3. What is Reconciliation?
→ The entire process of updating the UI efficiently,  **comparing (diffing)** the Virtual DOMs and **updating the Real DOM**. 



* **Real DOM** → Actual browser DOM.
* **Virtual DOM** → JavaScript copy.
* **Reconciliation** → Compare old vs new Virtual DOM.
* **Diffing** → Find the differences.
* **Commit** → Apply only those changes to the Real DOM.
