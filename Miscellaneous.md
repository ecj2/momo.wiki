These are miscellaneous methods.

***

**Momo.initialize()**

```js
Momo.initialize()
```

Initializes Momo.

_Return Value_
* Returns true if initialized successfully, or false otherwise

This method should be called before any other (with the exceptions being `Momo.makeColor()` and `Momo.setEntryPoint()`).

***

**Momo.getTime()**

```js
Momo.getTime()
```

Gets the number of seconds since the library was initialized.

_Return Value_
* Returns the number of seconds since the library was initialized

***

**Momo.setFrameRate()**

```js
Momo.setFrameRate(frame_rate)
```

Sets the frame-rate of the game loop. This can be called subsequent times to change the frame-rate on the fly.

_Parameters_
* frame_rate &ndash; Number of times to loop per second

***

**Momo.getFrameRate()**

```js
Momo.getFrameRate()
```

Gets the frame-rate of the game loop.

_Return Value_
* Returns the frame-rate of the game loop

***

**Momo.createLoop()**

```js
Momo.createLoop(procedure)
```

Creates a game loop to execute the procedure.

_Parameters_
* procedure &ndash; The procedure of the game loop

***

**Momo.setEntryPoint()**

```js
Momo.setEntryPoint(function_name)
```

Calls the specified function when the window loads.

_Parameters_
* function_name &ndash; Name of the function to call

This should be used to call the function where Momo is initialized.

***

**Momo.setBlendMode()**

```js
Momo.setBlendMode(mode)
```

Sets the blend mode on the target canvas.

_Parameters_
* mode &ndash; The blend mode to set on the target canvas

The following blend modes are available: `source-over`, `source-in`, `source-out`, `source-atop`, `destination-over`, `destination-in`, `destination-out`, `destination-atop`, `lighter`, `copy`, `xor`, `multiply`, `screen`, `overlay`, `darken`, `lighten`, `color-dodge`, `color-burn`, `hard-light`, `soft-light`, `difference`, `exclusion`, `hue`, `saturation`, `color`, and `luminosity`.