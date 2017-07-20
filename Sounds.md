Momo can load and play sound files.

***

**Momo.loadSound()**

```js
Momo.loadSound(file_name)
```

Loads a sound from a file.

_Parameters_
* file_name &ndash; Name of the sound file to be loaded

_Return Value_
* Returns a loaded sound object if successful, or false otherwise

If the Web browser can not play the audio format, this method will return false. MP3 is the recommended format.

***

**Momo.playSound()**

```js
Momo.playSound(sound, volume, speed, loop)
```

Plays a sound at a given volume, speed, and play mode.

_Parameters_
* sound &ndash; Sound which will be played
* volume &ndash; Number representing volume which ranges from 0.0 to 1.0
* speed &ndash; Number representing speed of playback which ranges from -1.0 to 2.0
* loop &ndash; Boolean which represents whether the sound should loop after finishing being played

A speed of -1.0 is backwards at normal speed; 1.0 is forwards at normal speed; and 2.0 is twice normal speed forwards. A volume of 0.0 is completely mute, and a volume of 1.0 is at 100%.

***

**Momo.stopSound()**

```js
Momo.stopSound(sound)
```

Stops a sound while it is playing and resets its position to 0.

_Parameters_
* sound &ndash; Sound which will be stopped

***

**Momo.pauseSound()**

Pauses a playing sound at its current position.

_Parameters_
* sound &ndash; Sound which will be paused

***

**Momo.resumeSound()**

```js
Momo.resumeSound(sound)
```

Resumes playing a paused sound from its paused position.

_Parameters_
* sound &ndash; Sound which will be resumed

***

**Momo.isSoundPaused()**

```js
Momo.isSoundPaused(sound)
```

Returns a Boolean for whether or not the given sound is paused.

_Parameters_
* sound &ndash; The sound object in question

_Return Value_
* Returns true if the sound is paused or false otherwise

***

**Momo.isSoundPlaying()**

```js
Momo.isSoundPlaying(sound)
```

Returns a Boolean for whether or not the given sound is being played.

_Parameters_
* sound &ndash; The sound object in question

_Return Value_
* Returns true if the sound is playing or false otherwise