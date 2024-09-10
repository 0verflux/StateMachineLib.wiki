## Definition
An enum of type `uint8_t` representing the status of a state within the state machine

```cpp
enum struct StateStatus : uint8_t
```

### Items
- **`Entering`**
  - The state is in the process of being entered.
  - Value: `1`
- **`Updating`**
  - State is currently in update status.
  - Value: `2`
- **`Exiting`**
  - State is is in the process of being exited
  - Value: `3`