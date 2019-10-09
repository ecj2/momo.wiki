Momo can load and play audio files as samples.

***

**Momo.loadSample()**

```js
Momo.loadSample(file_name)
```

Loads a sample from a file.

_Parameters_
* file_name &ndash; Name of the sample file to be loaded

_Return Value_
* Returns a `promise` object

_Note_

This method must be called with the `await` keyword within an `async` function in order to get the value of the returned `promise` object. The `promise` returns an object literal containing sample data if the sample is loaded successfully; it returns false if the file format is not supported, or if the file can not be loaded. MP3 is the recommended format.

***

**Momo.playSample()**

```js
Momo.playSample(sample, volume, speed, loop, identifier)
```

Plays a sample at a given volume, speed, and play mode.

_Parameters_
* sample &ndash; Sample which will be played
* volume &ndash; Number representing volume which ranges from 0.0 to 1.0
* speed &ndash; Number representing speed of playback which ranges from 0.0 to 2.0
* loop &ndash; Boolean which represents whether the sample should loop after finishing being played
* identifier &ndash; A unique ID referencing the sample instance

A speed of 1.0 is normal speed, 2.0 is twice normal speed, and anything less than 1.0 is a slower speed. A volume of 0.0 is completely mute, and a volume of 1.0 is at 100%.

***

**Momo.adjustSample()**

```js
Momo.adjustSample(identifier, volume, speed, loop)
```

Adjusts the parameters of a sample while it is playing.

_Parameters_

The same as `Momo.playSample()`.

***

**Momo.stopSample()**

```js
Momo.stopSample(identifier)
```

Stops a sample while it is playing and resets its position to 0.

_Parameters_
* identifier &ndash; The unique ID referencing the sample which will be stopped

***

**Momo.pauseSample()**

```js
Momo.pauseSample(identifier)
```

Pauses a playing sample at its current position.

_Parameters_
* identifier &ndash; The unique ID referencing the sample which will be paused

***

**Momo.resumeSample()**

```js
Momo.resumeSample(identifier)
```

Resumes playing a paused sample from its paused position.

_Parameters_
* identifier &ndash; The unique ID referencing the sample which will be resumed

***

**Momo.isSamplePaused()**

```js
Momo.isSamplePaused(identifier)
```

Returns a Boolean for whether or not the given sample is paused.

_Parameters_
* identifier &ndash; The unique ID referencing the sample instance in question

_Return Value_
* Returns true if the sample is paused or false otherwise

***

**Momo.isSamplePlaying()**

```js
Momo.isSamplePlaying(identifier)
```

Returns a Boolean for whether or not the given sample is being played.

_Parameters_
* identifier &ndash; The unique ID referencing the sample instance in question

_Return Value_
* Returns true if the sample is playing or false otherwise

***

**Momo.getSampleProperties()**

```js
Momo.getSampleProperties(identifier)
```

Returns an array of properties related to the given identifier.

_Parameters_
* identifier &ndash; The unique ID referencing the sample instance in question

_Return Value_
* Returns an array for `loop`, `speed`, and `volume`, or `undefined` if the identifier does not exist