Momo sports functionality for loading fonts and drawing text.

***

**Momo.loadFont()**

```js
Momo.loadFont(file_name, style = "normal", use_font_face = false)
```

Loads a font from a file.

_Parameters_
* file_name &ndash; Name of the font file to be loaded
* style &ndash; Optional string specifying style of the font*
* use_font_face &ndash; Optional Boolean specifying whether to load a font or use an existing one**

_Return Value_
* Returns a loaded font

It is best to use TTF/OTF or WOFF file formats, as those are the best supported formats among modern Web browsers.

\* Styles include `"normal"` (default), `"bold"`, `"italic"`, and `"oblique"`. The latter three can be combined; for example, `"bold italic"` results in text that is both bold and italic.

\** If `true`, the argument passed for `file_name` will be used to reference a font name for either a Web safe font or a font declared in CSS via `@font-face`. If `false`, `file_name` will be loaded via URI like normal.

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

Text alignment is set by passing `"left"`, `"right"`, or `"center"` to the `alignment` parameter.

See also: [Momo.makeColor()](https://github.com/ecj2/momo/wiki/Colors).