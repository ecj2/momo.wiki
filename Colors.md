Many of Momo's methods require setting a color.

***

**Momo.makeColor()**

```js
Momo.makeColor(r, g, b, a = 255)
```

Returns an object literal containing the specified color channels.

_Parameters_
* r &ndash; Red color channel
* g &ndash; Green color channel
* b &ndash; Blue color channel
* a &ndash; Optional alpha color channel

_Return Value_
* object literal &ndash; Object literal containing color channels

Color values range from 0 to 255. This method is used to set various fill and outline colors of [text](https://github.com/ecj2/momo/wiki/Fonts-and-Text), [primitives](https://github.com/ecj2/momo/wiki/Primitives), and more.