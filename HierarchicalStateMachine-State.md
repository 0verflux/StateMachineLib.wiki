## Definition
Represents a state within the hierarchical state machine. Each state has a parent state and function pointer callbacks: `enter`, `update`, and `exit`.
```cpp
template<class TContext>
struct HierarchicalStateMachine<TContext>::State : StateBase<TContext>
```

### Type Parameters
- **`TContext`**: The type of the context, which holds data or behavior relevant to the state machine.

### Inheritance
- [`StateBase<TContext>`](https://github.com/0verflux/StateMachine/wiki/StateBase) → `HierarchicalStateMachine<TContext>::State`

## Fields
- `HierarchicalStateMachine<TContext>::State* const parent`
  - The parent state of this state. If it's `nullptr`, then it's considered a root state.

## Constructors
- [`HierarchicalStateMachine<TContext>::State(HierarchicalStateMachine<TContext>::State*, StateCallback<TContext>, StateCallback<TContext>, StateCallback<TContext>)`](https://github.com/0verflux/StateMachine/wiki/HierarchicalStateMachine-State-ctor())
  - Initializes a `HierarchicalStateMachine<TContext>::State` instance.