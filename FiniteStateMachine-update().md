## Definition
Processes the state machine's update cycle

```cpp
void update();
```

### Remarks
The `update` method should be placed in a loop iteration (in environments like Arduino). It processes any queued state transitions and calls the current state's `update` callback.

### Usage
```cpp
void loop()
{
    fsm.update();
}
```
