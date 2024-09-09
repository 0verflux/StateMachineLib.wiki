Checks if the state machine is currently in the specified state.

```cpp
bool isInState(FiniteStateMachine<TContext>::State& state) const
```

### Parameters
- `state`: The state to be compared.

### Returns
`true` if the state is the current state, otherwise `false`.

### Remarks
This function allows querying whether the current state matches the provided state.\
Useful for controlling flow based on the state machine's active state.

### Usage
```cpp

struct FooContext; // implementation omitted for brevity

auto fooContext = FooContext();
auto autoFooStateMachine = FiniteStateMachine<FooContext>(&fooContext);
```