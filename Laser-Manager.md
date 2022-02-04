# Laser Manager

## Description
The Laser Manager is responsible for listening to the input trigger event to turn on/off the laser.

## Functions

### initialize()
The Laser Manager is initialized only once at the start of execution. When ran, initialize() registers the three pins of the laser as output, sets the laser's state to off, then registers a callback for the Input Manager, listening to the trigger event.

### triggerCallback(InputSource source, bool state)
When a trigger event occurs, triggerCallback() sets the state of the laser to be that of the trigger (which is active-low).
