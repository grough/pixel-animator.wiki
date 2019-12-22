The only thing you have to do to make an animation is write a special function named `colorize`. This function's job is to convert a pixel's position on the screen into a [color](https://github.com/grough/pixel-animator/wiki/Using-Color-%F0%9F%8C%88). You can see live code for each of the following five steps at [glitch.com/~pixel-animator-tutorial](https://glitch.com/~pixel-animator-tutorial).

## 1. A purple square

![A purple square](./example-1-1-square.gif)

Here each pixel says "_color me purple no matter what_".

```js
function colorize() {
  return "purple";
}
```

Since `colorize` runs for every pixel in every frame, simply returning a purple value will color every pixel in every frame purple.

<small>[Try this code](https://glitch.com/edit/#!/pixel-animator-tutorial?path=01-square.js)</small>

## 2. Lime row on a purple square

![Lime row on a purple square](./example-1-2-row.gif)

Here each pixel says "_If I'm in the third row, color me lime. If not, color me purple_".

```js
function colorize(pixel) {
  if (pixel.row == 2) {
    return "lime";
  } else {
    return "purple";
  }
}
```

We can use the `pixel` argument to ask questions about the current pixel's location. The question "_am I in the third row?_" translates to the expression `pixel.row == 2` in the `if` statement. Note: The third row belongs to the number `2` because we start counting rows at `0`.

<small>[Try this code](https://glitch.com/edit/#!/pixel-animator-tutorial?path=02-row.js)</small>

## 3. Lime dot on a purple square

![Lime dot on a purple square](./example-1-3-dot.gif)

Here each pixel says "_If I'm in the third row and the sixth column, color me lime. If not, color me purple_".

```js
function colorize(pixel) {
  if (pixel.row == 2 && pixel.column == 5) {
    return "lime";
  } else {
    return "purple";
  }
}
```

This step adds a second part to the question, asking which column the pixel is in. Since there's only one pixel that can be in both the second row _and_ the sixth column, we see a single green pixel. Note: The sixth column belongs to the number `5` because we start counting columns at `0`.

<small>[Try this code](https://glitch.com/edit/#!/pixel-animator-tutorial?path=03-dot.js)</small>

## 4. Blinking lime dot on a purple square

![Blinking lime dot on a purple square](./example-1-4-blinking-dot.gif)

Here each pixel says "_If I'm in the sixth column, third row, and my frame has an even number, color me lime. If not, color me purple_".

```js
function colorize({ column, row, frame }) {
  if (row == 2 && column == 5 && frame % 2 == 0) {
    return "lime";
  } else {
    return "purple";
  }
}
```

At this point we'll destructure the `pixel` argument into `{ column, row, frame }` to keep things tidy.

This step adds a third part to the question asking about which _frame_ the current pixel is in. The question "_Is my frame number even?_" translates to the expression `frame % 2 == 0` in the `if` statement. The frame number increases as time passes, counting up one by one. While the frame number is even, you'll see a lime pixel in the position given by `row == 2 && column == 5`. The passage of time causes the lime pixel to blink on and off.

<small>[Try this code](https://glitch.com/edit/#!/pixel-animator-tutorial?path=04-blinking-dot.js)</small>

---

At this point we've covered all three dimensions available to use in the `colorize` function: Two dimensions in space (given by `row`, `column`) and one in time (given by `frame`) .

---

## 5. Lime dot moving across a purple square

![Lime dot moving across a purple square](./example-1-5-moving-dot.gif)

Here each pixel says to itself, _"If both my column and row numbers are equal to my frame number, I should be lime. If not, make me purple_". This logic causes the lime pixel to trace a diagonal line as the frame number increases over time.

```js
function colorize({ column, row, frame }) {
  if (column == frame && row == frame) {
    return "lime";
  } else {
    return "purple";
  }
}
```

<small>[Try this code](https://glitch.com/edit/#!/pixel-animator-tutorial?path=05-moving-dot.js)</small>
