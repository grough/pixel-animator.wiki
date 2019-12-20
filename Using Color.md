Pixel Animator lets you express the colors you want to to render in a few different ways.

## Color names

Use any of the following names to pick from a palette of colors: `navy`, `blue`, `aqua`, `teal`, `olive`, `green`, `lime`, `yellow`, `orange`, `red`, `maroon`, `fuchsia`, `purple`, `black`, `gray`, `silver`. Just return a string, like this:

```js
function colorize() {
  return "purple";
}
```

## RGB hex codes

You can use hexadecimal color codes too. Don't forget the `#` character at the beginning!

```js
function colorize() {
  return "#3D9970";
}
```

## RGBA objects

Return an object with `red`, `green`, `blue`, `alpha` properties with values between `0` and `1`, like this:

```js
function colorize() {
  return { red: 0.5, green: 0.25, blue: 0.125, alpha: 1 };
}
```

All components are optional, so the following will render an opaque dark blue:

```js
function colorize() {
  return { blue: 0.25 };
}
```

This renders black:

```js
function colorize() {
  return {};
}
```

## Greyscale

Return a number between `0` and `1` to get a grey value between black and white. For example, the following will render a middle grey:

```js
function colorize() {
  return 0.5;
}
```

## Transparency

Returning `null` will render a transparent pixel. The following two functions have the same result:

```js
function colorize() {
  return null;
}
```

```js
function colorize() {
  return { alpha: 0 };
}
```
