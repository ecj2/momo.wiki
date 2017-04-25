Momo offers a few methods for interfacing with keyboard routines.

***

**Momo.isKeyUp()**

```js
Momo.isKeyUp(key_code)
```

Returns a Boolean for whether or not the given key is not being held down.

_Parameters_
* key_code &ndash; Key code for the key in question

_Return Value_
* Returns true if the key is not being held down or false otherwise

For one-time key releases, Momo.isKeyReleased() should be used instead.

***

**Momo.isKeyDown()**

```js
Momo.isKeyDown(key_code)
```

Returns a Boolean for whether or not the given key is being held down.

_Parameters_
* key_code &ndash; Key code for the key in question

_Return Value_
* Returns true if the key is being held down or false otherwise

For one-time key presses, Momo.isKeyPressed() should be used instead.

***

**Momo.isKeyPressed()**

```js
Momo.isKeyPressed(key_code)
```

Returns a Boolean for whether or not the given key was pressed down.

_Parameters_
* key_code &ndash; Key code for the key in question

_Return Value_
* Returns true if the key was pressed or false otherwise

This method only fires once per key press. For a continuous firing of key events, use Momo.isKeyDown() instead.

***

**Momo.isKeyReleased()**

```js
Momo.isKeyReleased(key_code)
```

Returns a Boolean for whether or not the given key was released.

_Parameters_
* key_code &ndash; Key code for the key in question

_Return Value_
* Returns true if the key was released or false otherwise

This method only fires once per key release. For a continuous firing of key events, use Momo.isKeyUp() instead.

***

**Momo.KEY_***

These members correspond with key codes and are intended to be passed to `Momo.isKeyPressed()` and `Momo.isKeyReleased()`.

```js
Momo.KEY_A ... Momo.KEY_Z
Momo.KEY_0 ... Momo.KEY_9
Momo.KEY_F1 ... Momo.KEY_F12
Momo.KEY_PAD_0 ... Momo.KEY_PAD_9

Momo.KEY_BACKSPACE
Momo.KEY_TAB
Momo.KEY_ENTER
Momo.KEY_SHIFT
Momo.KEY_CTRL
Momo.KEY_ALT
Momo.KEY_PAUSEBREAK
Momo.KEY_CAPSLOCK
Momo.KEY_ESCAPE
Momo.KEY_SPACE
Momo.KEY_PAGEUP
Momo.KEY_PAGEDOWN
Momo.KEY_END
Momo.KEY_HOME
Momo.KEY_LEFT
Momo.KEY_UP
Momo.KEY_RIGHT
Momo.KEY_DOWN
Momo.KEY_INSERT
Momo.KEY_DELETE
Momo.KEY_LMETA
Momo.KEY_RMETA
Momo.KEY_SELECT
Momo.KEY_MULTIPLY
Momo.KEY_ADD
Momo.KEY_SUBTRACT
Momo.KEY_DIVIDE
Momo.KEY_NUMLOCK
Momo.KEY_SCROLLLOCK
Momo.KEY_SEMICOLON
Momo.KEY_EQUALS
Momo.KEY_COMMA
Momo.KEY_DASH
Momo.KEY_PERIOD
Momo.KEY_FORWARDSLASH
Momo.KEY_TILDE
Momo.KEY_OPENBRACE
Momo.KEY_BACKSLASH
Momo.KEY_CLOSEBRACE
Momo.KEY_QUOTE
```

The meta key refers to the key with the Windows icon on Windows and the command key on Mac. To check for special characters that require shift to be pressed, such as "@", first check if the shift key is pressed, then check for the next desired key (see the example below).

```js
if (Momo.isKeyPressed(Momo.KEY_SHIFT) && Momo.isKeyPressed(Momo.KEY_2)) {

  // The keys "shift" and "2" are pressed, which makes the "@" key.
}
```