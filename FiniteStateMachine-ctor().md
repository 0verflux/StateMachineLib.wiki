Initializes a `FiniteStateMachine<TContext>` instance that has a specified context.

```cpp
FiniteStateMachine(TContext* context)
```

### Parameters
- `context`: The context to be used by the state machine.

### Remarks
The state machine uses a context of type `TContext` to share information between states.\
The context is passed to each state's callback, allowing the states to modify or query shared data.

### Usage
```cpp
// primitive context
int foo = 5;
FiniteStateMachine<int> fooSM1(&foo);

// user-defined context
struct FooContext; // implementation omitted for brevity
auto fooContext = FooContext();
auto fooSM2 = FiniteStateMachine<FooContext>(&fooContext);
```