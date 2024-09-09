## Definition
Represents a hierarchical state machine class that manages state transitions, in a form of hierarchy.\
This composite state structure allows it to form a hierarchy, enabling complex state behaviors such as entering/exiting nested states, or updating nested states.
```cpp
template<class TContext>
class HierarchicalStateMachine;
```
### Type Parameters
- **`TContext`**: The type of the context, which holds data or behavior relevant to the state machine.

## Structs
- [`HierarchicalStateMachine<TContext>::State`](https://github.com/0verflux/StateMachine/wiki/HierarchicalStateMachine-State)
  - Represents a state in the hierarchical state machine.

## Constructors
- [`HierarchicalStateMachine<TContext>(TContext*, bool = false)`](https://github.com/0verflux/StateMachine/wiki/HierarchicalStateMachine-ctor())
  - Initializes a `HierarchicalStateMachine<TContext>` instance that has a specified context and a boolean flag to enable deep transitions.

## Functions
- [`isInState(HierarchicalStateMachine<TContext>::State&)`](https://github.com/0verflux/StateMachine/wiki/HierarchicalStateMachine-isInState())
  - Checks if the state machine is currently in the specified state.
- [`transitionTo(HierarchicalStateMachine<TContext>::State&, bool = false)`](https://github.com/0verflux/StateMachine/wiki/HierarchicalStateMachine-transitionTo())
  - Transitions the state machine to a specified state.
- [`update()`](https://github.com/0verflux/StateMachine/wiki/HierarchicalStateMachine-update())
  - Processes the state machine's update cycle.