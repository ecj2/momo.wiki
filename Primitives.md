Momo offers a handful of methods for drawing filled and outlined versions of various primitives.

***

**Momo.drawArc()**

```js
Momo.drawArc(

  center_x,

  center_y,

  radius,

  start_angle,

  end_angle,

  fill_color,

  outline_color = undefined,

  outline_width = 0
)
```

Draws a filled arc with an optional outline.

_Parameters_
* center_x, center_y &ndash; Center of the arc
* radius &ndash; Radius of the arc in radians
* start_angle, end_angle &ndash; Start and end angles of the arc in radians
* fill_color &ndash; Fill color of the arc
* outline_color &ndash; Optional outline color of the arc
* outline_width &ndash; Optional width of the outline of the arc

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawPolygon()**

```js
Momo.drawPolygon(

  points,

  fill_color,

  outline_color = undefined,

  outline_width = 0,

  join = false
)
```

Draws a polygon.

_Parameters_
* points &ndash; Array of X and Y points of where to draw the polygon
* fill_color &ndash; Fill color of the polygon
* outline_color &ndash; Optional outline color of the polygon
* outline_width &ndash; Optional width of the outline of the polygon
* join &ndash; Optional Boolean for whether or not the outline should join with the first point

***

**Momo.drawLine()**

```js
Momo.drawLine(begin_x, begin_y, end_x, end_y, outline_color, outline_width)
```

Draws a line between two points.

_Parameters_
* begin_x, begin_y, end_x, end_y &ndash; Begin and end points of the line
* outline_color &ndash; Outline color of the line
* outline_width &ndash; Width of the outline of the line

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawPixel()**

```js
Momo.drawPixel(x, y, color)
```

Draws a single pixel.

_Parameters_
* x, y &ndash; Destination of the pixel
* color &ndash; Color of the pixel

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawCircle()**

```js
Momo.drawCircle(

  center_x,

  center_y,

  radius,

  fill_color,

  outline_color = undefined,

  outline_width = 0
)
```

Draws a filled circle with an optional outline.

_Parameters_
* center_x, center_y &ndash; Center of the circle
* radius &ndash; Radius of the circle in radians
* fill_color &ndash; Fill color of the circle
* outline_color &ndash; Optional outline color of the circle
* outline_width &ndash; Optional width of the outline of the circle

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawTriangle()**

```js
Momo.drawTriangle(

  x1,

  y1,

  x2,

  y2,

  x3,

  y3,

  fill_color,

  outline_color = undefined,

  outline_width = 0
)
```

Draws a filled triangle with an optional outline.

_Parameters_
* x1, y1, x2, y2, x3, y3 &ndash; Three points of the triangle
* fill_color &ndash; Fill color of the triangle
* outline_color &ndash; Optional outline color of the triangle
* outline_width &ndash; Optional width of the outline of the triangle

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawRectangle()**

```js
Momo.drawRectangle(

  begin_x,

  begin_y,

  end_x,

  end_y,

  fill_color,

  outline_color = undefined,

  outline_width = 0
)
```

Draws a filled rectangle with an optional outline.

_Parameters_
* begin_x, begin_y, end_x, end_y &ndash; Begin and end points of the rectangle
* fill_color &ndash; Fill color of the rectangle
* outline_color &ndash; Optional outline color of the rectangle
* outline_width &ndash; Optional width of the outline of the rectangle

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).