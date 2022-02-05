The Audio Manager is responsible for the configuration, playback, and management of the Audio hardware subsystem that is present on both platforms (Controller/Target). 

# External Functionality
* [`initialize(Scheduler *scheduler)`](#void-initializescheduler-scheduler)
* [`playAudio(String fileName)`](#void-playaudiostring-filename)
* [`bool isAudioPlaying()`](#bool-isaudioplaying)
## `void initialize(Scheduler *scheduler)`
`initialize` should be called at the beginning of execution of the system. This function registers the internal task for updating the audio buffer, establishes the audio managers, and loads a default start-up audio file.

This should only be called once - there is a check in place to make sure it isn't, but please don't try and break it. It only runs the first time.

## `void playAudio(String fileName)`
`playAudio` loads the given file into memory from the SPIFF system on the ESP32 and begins playback. The file MUST be in the uncompressed .wav (WAV) format. This also stops any currently playing audio to play the given audio file.

## `bool isAudioPlaying()`
`isAudioPlaying` queries the audio playback system to see if any track is currently playing.

# Internal Description
The AudioManager doesn't have to do too much work - it's mostly handled by the ESP8266Audio library. However, we still need to control that library. Most importantly for us, we need to ensure that when we're playing audio, we keep that audio buffer full. In order to accomplish this, we have an internal task, `taskAudioUpdate`, that runs quickly. Every time it runs, we load as much of the audio into the buffer as possible. Once the audio file ends, we stop this task until our next audio is triggered.