Momo features the ability to load image files and draw said images in various fashions.

***

**Momo.loadImage()**

```js
Momo.loadImage(file_name)
```

Loads an image from a file.

_Parameters_
* file_name &ndash; Name of the image to be loaded

_Return Value_
* Returns a loaded image

***

**Momo.getImageWidth()**

```js
Momo.getImageWidth(image)
```

Returns the width of a given image.

_Parameters_
* image &ndash; Image whose width will be returned

_Return Value_
* Returns an image's width in pixels

***

**Momo.getImageHeight()**

```js
Momo.getImageHeight(image)
```

Returns the height of a given image.

_Parameters_
* image &ndash; Image whose height will be returned

_Return Value_
* Returns an image's height in pixels

***

**Momo.drawImage()**

```js
Momo.drawImage(image, x, y)
```

Draws an image at the given coordinates using the specified image.

_Parameters_
* image &ndash; Image to be used for drawing
* x, y &ndash; Coordinates of where the image will be drawn

***

**Momo.drawScaledImage()**

```js
Momo.drawScaledImage(

  image,

  x,

  y,

  scale_width,

  scale_height
)
```

Draws a scaled image at the given coordinates using the specified image.

_Parameters_
* image &ndash; Image to be used for drawing
* x, y &ndash; Coordinates of where the image will be drawn
* scale_width, scale_height &ndash; Number of times the image will be scaled horizontally or vertically

***

**Momo.drawPartialImage()**

```js
Momo.drawPartialImage(

  image,

  start_x,

  start_y,

  width,

  height,

  x,

  y
)
```

Draws a partial region of an image at the given coordinates using the specified image.

_Parameters_
* image &ndash; Image to be used for drawing
* start_x, start_y &ndash; Starting position of the image to be drawn from
* width, height &ndash; Width and height of how much of the image should be drawn relative to the starting positions
* x, y &ndash; Coordinates of where the image will be drawn

***

**Momo.drawRotatedImage()**

```js
Momo.drawRotatedImage(

  image,

  center_x,

  center_y,

  draw_x,

  draw_y,

  angle
)
```

Draws an image rotated at the given coordinates using the specified image.

_Parameters_
* image &ndash; Image to be used for drawing
* center_x, center_y &ndash; Origin from which the image will be rotated
* draw_x, draw_y &ndash; Coordinates of where the image will be drawn
* angle &ndash; Angle of rotation in radians