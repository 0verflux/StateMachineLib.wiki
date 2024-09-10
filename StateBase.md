## Definition
A base structure representing a state in the state machine, with callback support for entering, updating and exiting the state.
```cpp
struct StateBase;
```
### Derived
- [`FiniteStateMachine<TContext>::State`](https://github.com/0verflux/StateMachine/wiki/FiniteStateMachine-State)
- [`HierarchicalStateMachine<TContext>::State`](https://github.com/0verflux/StateMachine/wiki/HierarchicalStateMachine-State)

## Constructors
- [`StateBase(StateCallback<TContext>, StateCallback<TContext>, StateCallback<TContext>)`](https://github.com/0verflux/StateMachine/wiki/StateBase-ctor())
  - Initializes a `StateBase<TContext>` instance that has a specified enter, update, and exit callbacks.

## Functions
- [`is(StateStatus)`](https://github.com/0verflux/StateMachine/wiki/StateBase-is())
  - Checks the current state status.
- [`enter(TContext* const)`](https://github.com/0verflux/StateMachine/wiki/StateBase-enter())
  - Executes the state's "enter" callback.
- [`update(TContext* const)`](https://github.com/0verflux/StateMachine/wiki/StateBase-update())
  - Executes the state's "update" callback.
- [`exit(TContext* const)`](https://github.com/0verflux/StateMachine/wiki/StateBase-exit())
  - Executes the state's "exit" callback.