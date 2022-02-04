# Laser Manager

The Laser Manager is responsible for listening to the input trigger event to turn on/off the laser.

## initialize()
The Laser Manager is initialized only once at the start of execution. When ran, the initialize() function registers the three pins of the laser as output, sets the laser's state to off, then registers a callback for the input manager, listening to the trigger event.

## triggerCallback(InputSource source, bool state)
When a trigger event occurs, the triggerCallback sets the state of the laser to be that of the trigger (which is active-low).
