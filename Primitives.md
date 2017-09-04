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

  color,

  thickness
)
```

Draws an outlined arc.

_Parameters_
* center_x, center_y &ndash; Center of the arc
* radius &ndash; Radius of the arc in radians
* start_angle, end_angle &ndash; Start and end angles of the arc in radians
* color &ndash; Outline color of the arc
* thickness &ndash; Thickness of the outline of the arc

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawFilledArc()**

```js
Momo.drawFilledArc(

  center_x,

  center_y,

  radius,

  start_angle,

  end_angle,

  color
)
```

Draws a filled arc.

_Parameters_
* center_x, center_y &ndash; Center of the arc
* radius &ndash; Radius of the arc in radians
* start_angle, end_angle &ndash; Start and end angles of the arc in radians
* color &ndash; Fill color of the arc

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawPolyline()**

```js
Momo.drawPolyline(

  points,

  color,

  thickness
)
```

Draws a polyline.

_Parameters_
* points &ndash; Array of X and Y points of where to draw the polyline
* color &ndash; Outline color of the polyline
* thickness &ndash; Thickness of the outline of the polyline

***

**Momo.drawPolygon()**

```js
Momo.drawPolygon(

  points,

  color,

  thickness
)
```

Draws an outlined polygon.

_Parameters_
* points &ndash; Array of X and Y points of where to draw the polygon
* color &ndash; Outline color of the polygon
* thickness &ndash; Thickness of the outline of the polygon

***

**Momo.drawFilledPolygon()**

```js
Momo.drawPolygon(

  points,

  color
)
```

Draws a filled polygon.

_Parameters_
* points &ndash; Array of X and Y points of where to draw the polygon
* color &ndash; Fill color of the polygon

***

**Momo.drawLine()**

```js
Momo.drawLine(

  begin_x,

  begin_y,

  end_x,

  end_y,

  color,

  thickness
)
```

Draws a line between two points.

_Parameters_
* begin_x, begin_y, end_x, end_y &ndash; Begin and end points of the line
* color &ndash; Outline color of the line
* thickness &ndash; Thickness of the outline of the line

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

  color,

  thickness
)
```

Draws an outlined circle.

_Parameters_
* center_x, center_y &ndash; Center of the circle
* radius &ndash; Radius of the circle in radians
* color &ndash; Outline color of the circle
* thickness &ndash; Thickness of the outline of the circle

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawFilledCircle()**

```js
Momo.drawFilledCircle(

  center_x,

  center_y,

  radius,

  color
)
```

Draws a filled circle.

_Parameters_
* center_x, center_y &ndash; Center of the circle
* radius &ndash; Radius of the circle in radians
* color &ndash; Fill color of the circle

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawEllipse()**

```js
Momo.drawEllipse(center_x, center_y, radius_x, radius_y, color, thickness)
```

Draws an outlined ellipse.

_Parameters_
* center_x, center_y &ndash; Center of the ellipse
* radius_x, radius_y &ndash; Radii of the ellipse in radians
* color &ndash; Outline color of the ellipse
* thickness &ndash; Thickness of the outline of the ellipse

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawFilledEllipse()**

```js
Momo.drawFilledEllipse(center_x, center_y, radius_x, radius_y, color)
```

Draws a filled ellipse.

_Parameters_
* center_x, center_y &ndash; Center of the ellipse
* radius_x, radius_y &ndash; Radii of the ellipse in radians
* color &ndash; Fill color of the ellipse

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawTriangle()**

```js
Momo.drawTriangle(

  x_1,

  y_1,

  x_2,

  y_2,

  x_3,

  y_3,

  color,

  thickness
)
```

Draws an outlined triangle.

_Parameters_
* x_1, y_1, x_2, y_2, x_3, y_3 &ndash; Three points of the triangle
* color &ndash; Outline color of the triangle
* thickness &ndash; Thickness of the outline of the triangle

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawTriangle()**

```js
Momo.drawTriangle(

  x_1,

  y_1,

  x_2,

  y_2,

  x_3,

  y_3,

  color
)
```

Draws a filled triangle.

_Parameters_
* x_1, y_1, x_2, y_2, x_3, y_3 &ndash; Three points of the triangle
* color &ndash; Fill color of the triangle

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawRectangle()**

```js
Momo.drawRectangle(

  begin_x,

  begin_y,

  end_x,

  end_y,

  color,

  thickness
)
```

Draws an outlined rectangle.

_Parameters_
* begin_x, begin_y, end_x, end_y &ndash; Begin and end points of the rectangle
* color &ndash; Outline color of the rectangle
* thickness &ndash; Thickness of the outline of the rectangle

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).

***

**Momo.drawFilledRectangle()**

```js
Momo.drawFilledRectangle(

  begin_x,

  begin_y,

  end_x,

  end_y,

  color
)
```

Draws a filled rectangle.

_Parameters_
* begin_x, begin_y, end_x, end_y &ndash; Begin and end points of the rectangle
* color &ndash; Fill color of the rectangle

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).