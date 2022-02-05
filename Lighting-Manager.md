The lighting manager exists exclusively on the "Target" platform, providing control for the integrated array of WS2182 LEDs, driven by the Adafruit NeoPixel library. It also houses a set of functions - or "Patterns" - that can be used for certain visual effects on the targets surface. These patterns behave according to settings that can be configured through various methods that are part of the `LightingManager` class.

# External Use
* [`void initialize(Scheduler *scheduler)`](#void-initializescheduler-scheduler)
* **Pattern Control**
  * [`void setPattern(LightingPattern pattern)`](#void-setpatternlightingpattern-pattern)
  * [`void startPattern()`](#void-startpattern)
  * [`void stopPattern()`](#void-stoppattern)
* **Pattern Configuration**
  * [`void setPrimaryColor(uint8_t r, uint8_t g, uint8_t b)`](#void-setprimarycoloruint8_t-r-uint8_t-g-uint8_t-b)
  * [`void setSecondaryColor(uint8_t r, uint8_t g, uint8_t b)`](#void-setsecondarycoloruint8_t-r-uint8_t-g-uint8_t-b)
  * [`void setTimeout(unsigned long timeout)`](#void-settimeoutunsigned-long-timeout)
  * [`void setClearOnStop(bool newClearOnStop)`](#void-setclearonstopbool-newclearonstop)
  * [`void setLoop(bool loopValue)`](#void-setloopbool-loopvalue)
* **Information**
  * [`LightingPattern getCurrentPattern()`](#lightingpattern-getcurrentlightingpattern)
  * [`bool isPlaying()`](#bool-isplaying)

## `void initialize(Scheduler *scheduler)`
A standard initialization function - should be called during device boot. Registers the internal task and establishes LED control.


## `void setPattern(LightingPattern pattern)`
This function changes the currently selected pattern to the one provided. This does not change any other settings, does not stop playback, and does not start playback. It is recommended that you stop the current pattern, change the pattern and settings as you see fit, then start the new pattern during regular operation.

It *shouldn't* break if you change the pattern during operation. It might even work. But I'm not promising stability.

## `void startPattern()`
Calling this function will restart playback of the currently selected pattern from the beginning. 

## `void stopPattern()`


## `void setPrimaryColor(uint8_t r, uint8_t g, uint8_t b)`
## `void setSecondaryColor(uint8_t r, uint8_t g, uint8_t b)`
## `void setTimeout(unsigned long timeout)`

## `void setClearOnStop(bool newClearOnStop)`
## `void setLoop(bool loopValue)`
## `LightingPattern getCurrentPattern()`
## `bool isPlaying()`


# Internal Use