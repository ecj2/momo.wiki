These methods are used to interface with the canvas, which is where everything is drawn.

***

**Momo.setCanvas()**

```js
Momo.setCanvas(canvas_identifier, canvas_width, canvas_height)
```

Sets the canvas to be used for drawing.

_Parameters_
* canvas_identifier &ndash; ID of the canvas element
* canvas_width &ndash; Desired width of the canvas
* canvas_height &ndash; Desired height of the canvas

***

**Momo.getCanvas()**

```js
Momo.getCanvas()
```

Gets the canvas that was created by `Momo.setCanvas()`.

_Return Value_
* Returns the equivalent of `document.getElementById(canvas_id)`.

***

**Momo.getCanvasContext()**

```js
Momo.getCanvasContext()
```

Gets the 2D context of the canvas.

_Return Value_
* Returns the equivalent of `document.getElementById(canvas_id).getContext("2d")`.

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

**Momo.resizeCanvas()**

```js
Momo.resizeCanvas(width, height)
```

Resizes the width and height of the main canvas. This is equivalent to calling `Momo.setCanvasWidth(width)` and `Momo.setCanvasHeight(height)`.

_Parameters_
* width &ndash; desired width of the canvas
* height &ndash; desired height of the canvas

***

**Momo.setCanvasWidth()**

```js
Momo.setCanvasWidth(width)
```

Sets the width of the main canvas. This is useful for resizing the canvas' width after calling `Momo.setCanvas()`.

_Parameters_
* width &ndash; desired width of the canvas

***

**Momo.setCanvasHeight()**

```js
Momo.setCanvasHeight(height)
```

Sets the height of the main canvas. This is useful for resizing the canvas' width after calling `Momo.setCanvas()`.

_Parameters_
* height &ndash; desired height of the canvas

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

***

**Momo.setTargetCanvas()**

```js
Momo.setTargetCanvas(target_canvas)
```

Sets which canvas should be used for future drawing routines. The main canvas is used by default.

_Parameters_
* target_canvas &ndash; The target canvas to use for future drawing routines

***

**Momo.getTargetCanvas()**

```js
Momo.getTargetCanvas()
```

Gets the canvas that is currently being used for drawing.

_Return Value_
* Returns the target canvas

***

**Momo.getTargetCanvasContext()**

```js
Momo.getTargetCanvasContext()
```

Gets the 2D context of the target canvas.

_Return Value_
* Returns the context of the target canvas

***

**Momo.getTargetCanvasWidth()**

```js
Momo.getTargetCanvasWidth()
```

Gets the width of the target canvas.

_Return Value_
* Returns the width of the target canvas in pixels

***

**Momo.getTargetCanvasHeight()**

```js
Momo.getTargetCanvasHeight()
```

Gets the height of the target canvas.

_Return Value_
* Returns the height of the target canvas in pixels

***

**Momo.getBitmapCanvas()**

```js
Momo.getBitmapCanvas(bitmap)
```

Gets the canvas belonging to the specified bitmap.

_Parameters_
* bitmap &ndash; Bitmap from which to get the canvas

_Return Value_
* Returns the bitmap's canvas

See also: [Momo.loadBitmap()](https://github.com/ecj2/momo/wiki/Bitmaps).

***

**Momo.getBitmapCanvasContext()**

```js
Momo.getBitmapCanvasContext(bitmap)
```

Gets the 2D context of the canvas belonging to the specified bitmap.

_Parameters_
* bitmap &ndash; Bitmap from which to get the canvas context

_Return Value_
* Returns the bitmap's 2D context

See also: [Momo.loadBitmap()](https://github.com/ecj2/momo/wiki/Bitmaps).

***

**Momo.scaleCanvas()**

```js
Momo.scaleCanvas(scale_width, scale_height)
```

Applies a scale transformation to the target canvas.

_Parameters_
* scale_width &ndash; Horizontal scale factor
* scale_height &ndash; Vertical scale factor

***

**Momo.rotateCanvas()**

```js
Momo.rotateCanvas(angle)
```

Applies a rotation transformation to the target canvas.

_Parameters_
* angle &ndash; Angle by which to rotate

***

**Momo.translateCanvas()**

```js
Momo.translateCanvas(x, y)
```

Applies a translation transformation to the target canvas.

_Parameters_
* x &ndash; How much to offset on the X axis
* y &ndash; How much to offset on the Y axis

***

**Momo.saveCanvasState()**

```js
Momo.saveCanvasState()
```

Saves the state of the target canvas.

***

**Momo.restoreCanvasState()**

```js
Momo.restoreCanvasState()
```

Restores the state of the target canvas.