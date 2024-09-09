## Definition
Represents a state in the finite state machine, containing callbacks for entering, updating, and exiting the state.
```cpp
template<class TContext>
struct FiniteStateMachine<TContext>::State : StateBase<TContext>
```

### Type Parameters
- **`TContext`**: The type of the context, which holds data or behavior relevant to the state machine.

### Inheritance
- [`StateBase<TContext>`](https://github.com/0verflux/StateMachine/wiki/StateBase) → `FiniteStateMachine<TContext>::State`

## Constructors
- [`FiniteStateMachine<TContext>::State(StateCallback<TContext>, StateCallback<TContext>, StateCallback<TContext>)`](https://github.com/0verflux/StateMachine/wiki/FiniteStateMachine-State-ctor())
  - Initializes a `FiniteStateMachine<TContext>::State` instance.