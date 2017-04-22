Momo makes it easy to interface with various mouse routines.

***

**Momo.getMouseX()**

```js
Momo.getMouseX()
```

Returns the mouse's X coordinate.

***

**Momo.getMouseY()**

```js
Momo.getMouseY()
```

Returns the mouse's Y coordinate.

***

**Momo.getMouseZ()**

```js
Momo.getMouseZ()
```

Returns the value of the mouse's scroll wheel.

***

**Momo.hideMouseCursor()**

```js
Momo.hideMouseCursor()
```

Hides the mouse cursor on the canvas.

***

**Momo.showMouseCursor()**

```js
Momo.showMouseCursor()
```

Shows the mouse cursor on the canvas.

***

**Momo.isMouseButtonPressed()**

```js
Momo.isMouseButtonPressed(button)
```

Returns a Boolean for whether or not the given button was pressed down.

_Parameters_
* button &ndash; The mouse button in question

_Return Value_
* Boolean &ndash; True if the button was pressed or false otherwise

Possible choices for the mouse button are `Momo.MOUSE_BUTTON_LEFT`, `Momo.MOUSE_BUTTON_RIGHT`, and `Momo.MOUSE_BUTTON_MIDDLE`. This method fires only once per mouse button press; use a local Boolean to check for continuous holding of a given mouse button if necessary.

***

**Momo.isMouseButtonReleased()**

```js
Momo.isMouseButtonReleased(button)
```

Returns a Boolean for whether or not the given button was released.

_Parameters_
* button &ndash; The mouse button in question

_Return Value_
* Boolean &ndash; True if the button was released or false otherwise

Possible choices for the mouse button are `Momo.MOUSE_BUTTON_LEFT`, `Momo.MOUSE_BUTTON_RIGHT`, and `Momo.MOUSE_BUTTON_MIDDLE`. This method fires only once per mouse button release; use a local Boolean to check for continuous releasing of a given mouse button if necessary.