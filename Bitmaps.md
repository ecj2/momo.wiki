Momo features the ability to load bitmaps and draw said bitmaps in various fashions.

***

**Momo.loadBitmap()**

```js
Momo.loadBitmap(file_name)
```

Loads a bitmap from a file.

_Parameters_
* file_name &ndash; Name of the bitmap to be loaded

_Return Value_
* Returns a `promise` object

_Note_

This method must be called with the `await` keyword within an `async` function in order to get the value of the returned `promise` object. The `promise` returns an object literal containing bitmap data if the bitmap file is loaded successfully, or false if not.

***

**Momo.getBitmapWidth()**

```js
Momo.getBitmapWidth(bitmap)
```

Returns the width of a given bitmap.

_Parameters_
* bitmap &ndash; Bitmap whose width will be returned

_Return Value_
* Returns a bitmap's width in pixels

***

**Momo.getBitmapHeight()**

```js
Momo.getBitmapHeight(bitmap)
```

Returns the height of a given bitmap.

_Parameters_
* bitmap &ndash; Bitmap whose height will be returned

_Return Value_
* Returns a bitmap's height in pixels

***

**Momo.drawBitmap()**

```js
Momo.drawBitmap(bitmap, x, y)
```

Draws a bitmap at the given coordinates using the specified bitmap.

_Parameters_
* bitmap &ndash; Bitmap to be used for drawing
* x, y &ndash; Coordinates of where the bitmap will be drawn

***

**Momo.drawScaledBitmap()**

```js
Momo.drawScaledBitmap(

  bitmap,

  origin_x,

  origin_y,

  scale_width,

  scale_height,

  x,

  y
)
```

Draws a scaled bitmap at the given coordinates using the specified bitmap.

_Parameters_
* bitmap &ndash; Bitmap to be used for drawing
* origin_x, origin_y &ndash; Origin from which to scale (relative to the bitmap's dimensions)
* scale_width, scale_height &ndash; Number of times the bitmap will be scaled horizontally or vertically
* x, y &ndash; Coordinates of where the bitmap will be drawn

***

**Momo.drawTintedBitmap()**

```js
Momo.drawTintedBitmap(

  bitmap,

  tint,

  x,

  y
)
```

Draws a tinted bitmap at the given coordinates using the specified tint.

_Parameters_
* bitmap &ndash; Bitmap to be used for drawing
* tint &ndash; Color to use for the tint
* x, y &ndash; Coordinates of where the bitmap will be drawn

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawClippedBitmap()**

```js
Momo.drawClippedBitmap(

  bitmap,

  start_x,

  start_y,

  width,

  height,

  x,

  y
)
```

Draws a clipped region of a bitmap at the given coordinates using the specified bitmap.

_Parameters_
* bitmap &ndash; Bitmap to be used for drawing
* start_x, start_y &ndash; Starting position of the bitmap to be drawn from
* width, height &ndash; Width and height of how much of the bitmap should be drawn relative to the starting positions
* x, y &ndash; Coordinates of where the bitmap will be drawn

***

**Momo.drawRotatedBitmap()**

```js
Momo.drawRotatedBitmap(

  bitmap,

  center_x,

  center_y,

  draw_x,

  draw_y,

  angle
)
```

Draws a bitmap rotated at the given coordinates using the specified bitmap.

_Parameters_
* bitmap &ndash; Bitmap to be used for drawing
* center_x, center_y &ndash; Origin from which the bitmap will be rotated
* draw_x, draw_y &ndash; Coordinates of where the bitmap will be drawn
* angle &ndash; Angle of rotation in radians

***

**Momo.createBitmap()**

```js
Momo.createBitmap(

  width,

  height
)
```

Creates an empty bitmap with the specified dimensions. This is useful for creating buffers and off-screen canvases.

_Parameters_
* width &ndash; Desired width of the new bitmap
* height &ndash; Desired height of the new bitmap

_Return Value_
* Returns an empty bitmap matching the specified dimensions

***

**Momo.createTintedBitmap()**

```js
Momo.createTintedBitmap(

  bitmap,

  tint
)
```

Creates a new bitmap with a tint applied to the source bitmap.

_Parameters_
* bitmap &ndash; Bitmap to be used for drawing
* tint &ndash; Color to use for the tint

_Return Value_
* Returns a tinted version of the source bitmap as a new bitmap

***

**Momo.createClippedBitmap()**

```js
Momo.createClippedBitmap(

  bitmap,

  start_x,

  start_y,

  width,

  height
)
```

Creates a new bitmap from the clipped regions of another bitmap.

_Parameters_
* bitmap &ndash; Source bitmap to be clipped from
* start_x, start_y &ndash; Starting positions from which to clip the bitmap
* width, height &ndash; Distance from starting positions from which to end the clipped area

_Return Value_
* Returns a new bitmap containing the clipped regions of the source bitmap

***

***Momo.getBackBuffer()***

```js
Momo.getBackBuffer()
```

Gets the content of the main canvas and returns it as a bitmap.

_Return Value_
* Returns a bitmap object literal