## Definition
An alias for a callback function to be executed during state transitions

```cpp
template<class TContext>
using StateCallback = void (*)(TContext* const);
```

### Type Parameters
- `TContext`: The type of context associated with the state machine.
