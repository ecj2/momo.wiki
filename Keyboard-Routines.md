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

**Key Codes**

Key codes are strings which represent individual keys on the keyboard; they are to be used in conjunction with the various keyboard methods.

```js
"any"

"a" ... "z"
"0" ... "9"
"f1" ... "f12"
"pad_0" ... "pad_9"

"backspace"
"tab"
"enter"
"shift"
"ctrl"
"alt"
"pausebreak"
"capslock"
"escape"
"space"
"pageup"
"pagedown"
"end"
"home"
"left"
"up"
"right"
"down"
"insert"
"delete"
"lmeta"
"rmeta"
"select"
"multiply"
"add"
"subtract"
"divide"
"numlock"
"scrolllock"
"semicolon"
"equals"
"comma"
"dash"
"period"
"forwardslash"
"tilde"
"openbrace"
"backslash"
"closebrace"
"quote"
```

The "any" key literally checks to see if any key matches an event. Among other uses, this can be useful for creating games that display "press any key to continue". Keep in mind that using "any" in conjunction with `Momo.isKeyUp()` will always return true, as there is always at least one key that is up.

The meta key refers to the key with the Windows icon on Windows and the command key on Mac. To check for special characters that require shift to be pressed, such as "@", first check if the shift key is pressed, then check for the next desired key (see the example below).

```js
if (Momo.isKeyPressed("shift") && Momo.isKeyPressed("2")) {

  // The keys "shift" and "2" are pressed, which makes the "@" key.
}
```