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
```cpp
bool InputManager::getInputState(InputSource source)
```
Returns the current state of the given input. If InputSource::ALL is given as the input, this function will always return false. 

Note: This function does not poll the hardware pins to fetch the
current state of that given source - it recalls the last state of the
input from memory. This is faster / more efficient than simply attempting a digitalRead on a pin,
as it just reads directly from memory.

An example below, where the current button state is fetched, then printed:
```cpp
void printButtonStateCallback()
{
  bool currentState = inputManager.getInputState(InputSource::EXAMPLE);
  Serial.printf("Current button state: %d\n", currentState);
}
```

### Callbacks
If you wish to have a function called every time an input changes - or just filtered down to a specific input source - you can use the callback functionality of the InputManager. Firstly, let's look at the anatomy of a InputReceivedCallback:
```cpp
typedef void(*InputReceivedCallback)(InputSource source, bool state)
```
Any function you wish to act as a callback *must* take the arguments `InputSource source, bool state`.

`source` is the input from which the callback came - it should always be the same as the InputSource this callback is subscribed to but may vary if you've subscribed this callback to `InputSource::ALL`.

`state` is the new state of the input source. If this callback is executed, that is because this `state` has changed.


#### Registering a Callback
You can register a function to act as a callback via `InputSource::registerInputCallback(InputReceivedCallback callback, InputSource source)`.

`callback` is your function to be called as a callback.

`source` is a filter, as to what InputSources can trigger this callback. Use `InputSource::ALL` to receive callbacks for all input events.

#### De-Registering a Callback
You can remove a callback from an input source via the `InputSource::deregisterInputCallback(InputReceivedCallback callback, InputSource source)` command.

`callback` is the function to remove from the list of callbacks.

`source` is the filter - it must match whatever filter you used initially.

**NOTES**: 
* If InputSource:ALL is provided as the source, then the callback will be removed from the ALL list - NOT removed from every possible list.
* Callbacks are removed one at a time - if multiple of the same callbacks are associated with the same source, only the first one will be removed each time. Successive calls must be made for each de-registration.

## Internally (Expanding Inputs)
While I've attempted to make this process as simple as possible, it still involves adding multiple functions and tying them together at specific times. So, let's approach this as a guide for adding a dummy input, one we'll call `DUMMY_INPUT`.

#### Step 1: Defining Constants
As with any input, we must start by defining the input's pin, as well as adding it to our InputSource enum. In `input_manager.h`, go to the section with the defines and add in a newline, like:
```cpp
#define PIN_DUMMY_INPUT XX
```
where `XX` is the GPIO pin the input is attached to. In our `InputSource` enum in that same file, just add `DUMMY_INPUT` as a new line.

#### Step 2: Defining tasks/callbacks
Inputs work on our system via hardware interrupts on the GPIO pins - once an interrupt is called, we enable a task specific to that button.

We need to define the internal callbacks and the task for this `DUMMY_INPUT`. These lines go inside `input_manager.h`, as well, defining these members as part of the `private` section of the class.
```cpp
static Task dummyInputResponseTask;
static void dummyInputCallback();
static void IRAM_ATTR dummyInputInterrupt();
```
The first line defines the Task which manages when the internal input callback is called, the second line defines the internal callback itself, and the third line defines an InterruptServiceRoutine function which is used to enable/restart the Task.

#### Step 3: Registering Tasks & Interrupts
Moving to `input_manager.cpp`, you must re-state the `Task` to ensure it is created when our class is created. This goes near the top of the file, but is a single line like
```cpp
Task InputManager::dummyInputResponseTask;
```

Inside of `InputManager::initialize` we insert two snippets - the first, creating the task and registering it to our scheduler. The second, registering the pin as input and attaching the interrupt.
```cpp
dummyInputResponseTask.setInterval(TASK_IMMEDIATE);
dummyInputResponseTask.setIterations(TASK_ONCE);
dummyInputResponseTask.setCallback(&InputManager::dummyInputCallback);
(*scheduler).addTask(dummyInputResponseTask);
```
```cpp
pinMode(PIN_DUMMY_INPUT, INPUT);
attachInterrupt(digitalPinToInterrupt(PIN_DUMMY_INPUT), InputManager::dummyInputInterrupt, CHANGE);
```
You can adjust the attachInterrupt trigger if you'd like to ensure the system only cares about when the input is `FALLING`/`RISING`, but it is recommended to keep it on `CHANGE` for flexibility's sake.

#### Step 4: Write the internal interrupts
At the bottom of `input_manager.cpp`, write the implementations for `dummyInputCallback` and `dummyInputInterrupt`:
```cpp
void InputManager::dummyInputInterrupt()
{
    // Restart / enable the dummyInputResponseTask
    InputManager::dummyInputResponseTask.restart();
}
```
This interrupt is the ISR function and should do as little as possible. In our case, we're just telling the response task to restart its counter and run as soon as possible.
```cpp
void InputManager::dummyInputCallback()
{
    // Fetch the data for this button
    bool state = (digitalRead(PIN_DUMMY_INPUT) == 1);
    // Call the callback thing
    inputHappened(InputSource::DUMMY_INPUT, state);
}
```
This is the function called by the task when it is able - we can do more complicated stuff here, but we hand the callback off to the `inputHappened` function, which handles storing the changed state and triggering other callbacks.