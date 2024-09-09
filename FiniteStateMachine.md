## Definition
Represents a finite state machine class that manages the transitions and execution of states.
```cpp
template<class TContext>
class FiniteStateMachine;
```
### Type Parameters
- **`TContext`**: The type of the context, which holds data or behavior relevant to the state machine.

## Structs
- [`FiniteStateMachine<TContext>::State`](https://github.com/0verflux/StateMachine/wiki/FiniteStateMachine-State)
  - Represents a state in the finite state machine.

## Constructors
- [`FiniteStateMachine<TContext>(TContext*)`](https://github.com/0verflux/StateMachine/wiki/FiniteStateMachine-ctor())
  - Initializes a `FiniteStateMachine<TContext>` instance that has a specified context.

## Functions
- [`isInState(FiniteStateMachine<TContext>::State&)`](https://github.com/0verflux/StateMachine/wiki/FiniteStateMachine-isInState())
  - Checks if the state machine is currently in the specified state.
- [`transitionTo(FiniteStateMachine<TContext>::State&, bool = false)`](https://github.com/0verflux/StateMachine/wiki/FiniteStateMachine-transitionTo())
  - Transitions the state machine to a specified state.
- [`update()`](https://github.com/0verflux/StateMachine/wiki/FiniteStateMachine-update())
  - Processes the state machine's update cycle.