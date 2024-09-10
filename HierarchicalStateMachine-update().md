## Definition
Updates the state machine by processing all queued transitions, including the update callbacks of the current state.

```cpp
void update();
```

### Remarks
This function processes any transitions that have been queued, including state updates, by calling their respective update callbacks.

### Usage
```cpp
void loop()
{
    hsm.update();
}
```
