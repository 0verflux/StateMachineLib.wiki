## Definition
An alias for a callback function that is used on [`StateBase<TContext>`](https://github.com/0verflux/StateMachine/wiki/StateBase).

```cpp
template<class TContext>
using StateCallback = void (*)(TContext* const);
```

### Type Parameters
- `TContext`: The type of context associated with the state machine.
