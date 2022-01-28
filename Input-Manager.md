# Input Manager

The Input Manager is responsible for establishing input pins and recording input events, as well as distributing input events to any other manager or module that needs it.

## Input Sources
The following table contains the set of `InputSource` options available
| InputSource | Platform | Description | Pin |
| -: | :- | :- | :- |
| `BUTTON_LEFT` | Controller | The left input button on the controller, used for navigating menus. | 36 |
| `BUTTON_RIGHT` | Controller | The right input button on the controller, used for navigating menus. | 37 |
| `BUTTON_TRIGGER` | Controller | The primary trigger button on the controller, used for navigating menus and for gameplay. | 22 |
| `BUTTON_PAIR` | Target | The Pairing button on the target, used for setting the device into a "Pairing" state | 36 |
| `PHOTOTRANSISTOR` | Target | The phototransistor on the target, used for detecting laser hits on the target. | 18 |
| `EXAMPLE` | None | This is a dummy, testing value used for exhibition. It is unused in the final system, and should not be used. | 14 |
| `ALL` | Both | A dummy source used for unfiltered callbacks. Does not correspond to a physical input on the device. | N/A |

# Using the Input Manager
## Externally
The most frequent use of the Input Manager is externally - other hardware managers or logic modules using the functions provided by the Input Manager to listen to input events or fetching the current state of the input source. 

### Direct Access
The input manager tracks the current state of each input through the use of interrupts and callbacks - adjusting a variable in memory in order to store that value. It's easy to fetch the current data, just use the following function:
```c
bool InputManager::getInputState(InputSource source)
```
Returns the current state of the given input. If InputSource::ALL is given as the input, this function will always return false. 

Note: This function does not poll the hardware pins to fetch the
current state of that given source - it recalls the last state of the
input from memory. This is faster / more efficient than simply attempting a digitalRead on a pin,
as it just reads directly from memory.

An example below, where :
```c
void printButtonStateCallback()
{
  bool currentState = inputManager.getInputState(InputSource::EXAMPLE);
  Serial.printf("Current button state: %d\n", currentState);
}
```

### Callbacks
If you wish to have a function called every time an input changes - or just filtered down to a specific input source - you can use the callback functionality of the InputManager. Firstly, let's look at the anatomy of a InputReceivedCallback:
```c
typedef void(*InputReceivedCallback)(InputSource source, bool state)
```



## Internally