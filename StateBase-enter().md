## Definition
Executes the State's "enter" callback.

```cpp
template<class TContext>
void enter(TContext* const context) const
```
### Type Parameters
- `TContext`: The type of the context, which holds data or behavior relevant to the state machine.
### Parameters
- `context`: The context to be used by the state machine.
