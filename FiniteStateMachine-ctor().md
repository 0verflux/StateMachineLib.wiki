Initializes a `FiniteStateMachine<TContext>` instance that has a specified context.

```cpp
FiniteStateMachine(TContext* context)
```

**Parameters**\
➤ `context`: The context to be used by the state machine.

**Usage**
```cpp

struct FooContext; // implementation omitted for brevity

auto fooContext = FooContext();
auto autoFooStateMachine = FiniteStateMachine<FooContext>(&fooContext);
```