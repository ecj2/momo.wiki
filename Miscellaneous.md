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

**Momo.resourcesLoaded()**

```js
Momo.resourcesLoaded(procedure)
```

Executes a procedure after all resources have loaded.

_Parameters_
* procedure &ndash; The procedure to call

The procedure should be a function.

***

**Momo.createLoop()**

```js
Momo.createLoop(procedure)
```

Creates a game loop to execute the procedure.

_Parameters_
* procedure &ndash; The procedure of the game loop

The procedure should be a function. This method should be called within the procedure of Momo.resourcesLoaded().

***

**Momo.setEntryPoint()**

```js
Momo.setEntryPoint(function_name)
```

Calls the specified function when the window loads.

_Parameters_
* function_name &ndash; Name of the function to call

This should be used to call the function where Momo is initialized.