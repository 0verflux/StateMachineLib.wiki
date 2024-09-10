## Definition
Executes the State's "exit" callback.

```cpp
template<class TContext>
void exit(TContext* const context) const
```
### Type Parameters
- `TContext`: The type of the context, which holds data or behavior relevant to the state machine.
### Parameters
- `context`: The context to be used by the state machine.
