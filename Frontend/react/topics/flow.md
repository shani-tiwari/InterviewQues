## React rendering flow

User Action / State Change
          ↓
setState() / dispatch()
          ↓
Component Re-renders
          ↓
New Virtual DOM
          ↓
Reconciliation (Compare old vs new)
          ↓
Diffing (Find changes)
          ↓
Update Real DOM
          ↓
Browser Paint (UI Updated)


---

## Memory Trick

State Change
    ↓
Render
    ↓
Virtual DOM
    ↓
Reconciliation
    ↓
Diffing
    ↓
Real DOM
    ↓
Paint