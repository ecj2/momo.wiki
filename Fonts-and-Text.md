Momo sports functionality for loading fonts and drawing text.

***

**Momo.loadFont()**

```js
Momo.loadFont(file_name)
```

Loads a font from a file.

_Parameters_
* file_name &ndash; Name of the font file to be loaded

_Return Value_
* Returns a loaded font

It is best to use TTF/OTF or WOFF file formats, as those are the best supported formats among modern Web browsers.

***

**Momo.drawText()**

```js
Momo.drawText(

  font,

  fill_color,

  size,

  x,

  y,

  alignment,

  text,

  outline_color = undefined,

  outline_width = 0
)
```

Draws text at the given position using the specified font.

_Parameters_
* font &ndash; Font to be used for drawing text
* fill_color &ndash; Fill color of the text
* size &ndash; Size of the font in pixels
* x, y &ndash; Position of where the text will be drawn
* alignment &ndash; Alignment of the text
* text &ndash; Text that will be drawn
* outline_color – Optional outline color of the text
* outline_width – Optional width of the outline of the text

Text alignment is set by passing `Momo.TEXT_ALIGN_LEFT`, `Momo.TEXT_ALIGN_RIGHT`, or `Momo.TEXT_ALIGN_CENTER` to the `alignment` parameter.

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).