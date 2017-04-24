These methods are used to interface with the canvas, which is where everything is drawn.

***

**Momo.setCanvas()**

```js
Momo.setCanvas(canvas_id, canvas_width, canvas_height)
```

Sets the canvas to be used for drawing.

_Parameters_
* canvas_id &ndash; ID of the canvas element
* canvas_width &ndash; Desired width of the canvas
* canvas_height &ndash; Desired height of the canvas

***

**Momo.clearCanvas()**

```js
Momo.clearCanvas(color)
```

Clears the contents of the canvas.

_Parameters_
* color &ndash; Color to clear the canvas with

The canvas should be cleared before rendering each frame.

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.getCanvasWidth()**

```js
Momo.getCanvasWidth()
```

Gets the width of the canvas.

_Return Value_
* Returns the width of the canvas in pixels

***

**Momo.getCanvasHeight()**

```js
Momo.getCanvasHeight()
```

Gets the height of the canvas.

_Return Value_
* Returns the height of the canvas in pixels