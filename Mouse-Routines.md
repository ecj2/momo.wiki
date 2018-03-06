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

**Momo.isMouseCursorHidden()**

```js
Momo.isMouseCursorHidden()
```

Checks if the mouse cursor is hidden.

_Return Value_
* Returns true if the mouse cursor is hidden or false otherwise

***

**Momo.isMouseFocused()**

```js
Momo.isMouseFocused()
```

Returns a Boolean for whether or not the mouse is within (hovering over) the main canvas' boundaries.

_Return Value_
* Returns true if the mouse is within the canvas' boundaries or false otherwise

***

**Momo.isMouseButtonUp()**

```js
Momo.isMouseButtonUp(button)
```

Returns a Boolean for whether or not the given button is up (not being held down).

_Parameters_
* button &ndash; The mouse button in question

_Return Value_
* Returns true if the button is not being held down or false otherwise

This methods fires continuously. For one-time button releases, `Momo.isMouseButtonReleased()` should be used instead.

***

**Momo.isMouseButtonDown()**

```js
Momo.isMouseButtonDown(button)
```

Returns a Boolean for whether or not the given button is being held down.

_Parameters_
* button &ndash; The mouse button in question

_Return Value_
* Returns true if the button is being held down or false otherwise

This methods fires continuously. For one-time button presses, `Momo.isMouseButtonPressed()` should be used instead.

***

**Momo.isMouseButtonPressed()**

```js
Momo.isMouseButtonPressed(button)
```

Returns a Boolean for whether or not the given button was pressed down.

_Parameters_
* button &ndash; The mouse button in question

_Return Value_
* True if the button was pressed or false otherwise

This methods fires once per mouse button press. For continuous firing, use `Momo.isMouseButtonDown()` instead.

***

**Momo.isMouseButtonReleased()**

```js
Momo.isMouseButtonReleased(button)
```

Returns a Boolean for whether or not the given button was released.

_Parameters_
* button &ndash; The mouse button in question

_Return Value_
* True if the button was released or false otherwise

This methods fires once per mouse release press. For continuous firing, use `Momo.isMouseButtonUp()` instead.

***

**Momo.lockMouse()**

```js
Momo.lockMouse()
```

Locks the mouse to the canvas.

_Return Value_
* No return value

_Example_
```js

// Lock the mouse to the canvas upon clicking on the canvas.
Momo.getCanvas().onclick = () => {

  Momo.lockMouse();
};
```

***

**Momo.unlockMouse()**

```js
Momo.unlockMouse()
```

Unlocks the mouse from the canvas.

_Return Value_
* No return value

***

**Momo.isMouseLocked()**

```js
Momo.isMouseLocked()
```

Checks if the mouse is locked to the canvas.

_Return Value_
* Returns true if the mouse is locked or false otherwise

***

**Mouse Buttons**

Strings representing the three mouse buttons (left, middle, and right) are to be used in conjunction with various mouse methods.

```js
"left"
"right"
"middle"
```

For example, to check if the left mouse button has been released, the following would be used:

```js
if (Momo.isMouseButtonReleased("left")) {

  // The left mouse button has been released.
}
```

Additionally, "any" can be used with any of the button-checking methods. This literally checks whether or not any button matches a given event. Keep in mind that using "any" in conjunction with `Momo.isMouseButtonUp()` will return true unless all mouse buttons (left, right, and middle) are pressed down.