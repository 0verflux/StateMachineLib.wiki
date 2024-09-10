## Definition
A generic state machine handler class that manages state transitions and execution for a state machine.\
Can be used as the core handler for different types of state machines, including Finite State Machines (FSM) and Hierarchical State Machines (HSM). It queues and processes state transitions and provides hooks for entering, updating, and exiting states.

Uses a queue that holds the type of callback to execute, a pointer to the reference of a state, and a pointer to the destination state. The size of the queue depends on the value of `SZ` + 1.
```cpp
class StateMachineHandler
```

## Constructors
- [`StateMachineHandler(TContext* context)`](https://github.com/0verflux/StateMachine/wiki/StateMachineHandler-ctor())
  - Initializes a `StateMachineHandler` class with a specified context.

## Functions
- [`getNextState()`](https://github.com/0verflux/StateMachine/wiki/StateMachineHandler-getNextState())
  - Retrieves the next state to which the state machine will transition.
- [`getActiveState()`](https://github.com/0verflux/StateMachine/wiki/StateMachineHandler-getActiveState())
  - Retrieves the currently active state.
- [`isInState(StateBase<TContext>&)`](https://github.com/0verflux/StateMachine/wiki/StateMachineHandler-isInState())
  - Checks if the current state of the state machine is the specified state.
- [`setNextState(StateBase<TContext>*)`](https://github.com/0verflux/StateMachine/wiki/StateMachineHandler-setNextState())
  - Sets the next state for the state machine to transition to.
- [`queueTransition(StateStatus status, StateBase<TContext>*)`](https://github.com/0verflux/StateMachine/wiki/StateMachineHandler-queueTransition())
  - Queues a state transition with a specified state status to execute.
- [`beginTransitionQueue()`](https://github.com/0verflux/StateMachine/wiki/StateMachineHandler-beginTransitionQueue())
  - Begins a new transition queue.
- [`endTransitionQueue(StateBase<TContext>*)`](https://github.com/0verflux/StateMachine/wiki/StateMachineHandler-endTransitionQueue())
  - Queues the final transition, marking the end of the transition queue.
- [`execute()`](https://github.com/0verflux/StateMachine/wiki/StateMachineHandler-execute())
  - executes all queued state transitions, calling the appropriate callbacks for each state.