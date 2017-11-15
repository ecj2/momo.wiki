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