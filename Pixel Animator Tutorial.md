## 1. A blue square

![A blue square](./example-1-1-blue-square.gif)

Here each pixel says "_color me blue no matter what_".

```js
function colorize() {
  return { blue: 1 };
}
```

Since `colorize` runs for every pixel in every frame, simply returning a blue value will color every pixel in each frame blue.

<small>[Try this code]()</small>

## 2. Green row on a blue square

![A blue square](./example-1-2-green-row.gif)

Here each pixel says to itself, "_If I'm in the third row, color me green. If not, color me blue_".

```js
function colorize(pixel) {
  if (pixel.row == 2) {
    return { green: 1 };
  } else {
    return { blue: 1 };
  }
}
```

We can use the `pixel` argument to ask questions about the current pixel's location. The question "_am I in the third row?_" translates to the expression `pixel.row == 2` in the `if` statement. Note: The third row belongs to the number `2` because we start counting rows at `0`.

<small>[Try this code]()</small>

## 3. Green dot on a blue square

![A blue square](./example-1-3-green-dot.gif)

Here each pixel says to itself, "_If I'm in the third row and the sixth column, color me green. If not, color me blue_".

```js
function colorize(pixel) {
  if (pixel.row == 2 && pixel.column == 5) {
    return { green: 1 };
  } else {
    return { blue: 1 };
  }
}
```

This step adds a second part to the question, asking which column the pixel is in. Since there's only one pixel that can be in both the second row _and_ the sixth column, we see a single green pixel. Note: The sixth column belongs to the number `5` because we start counting columns at `0`.

<small>[Try this code]()</small>

## 4. Blinking green dot on a blue square

![A blue square](./example-1-4-blinking-dot.gif)

Here each pixel says to itself, "_If I'm in the sixth column, third row, and the frame I belong to has an even number, I color me green. If not, color me blue_".

```js
function colorize({ column, row, frame }) {
  if (row == 2 && column == 5 && frame % 2 == 0) {
    return { green: 1 };
  } else {
    return { blue: 1 };
  }
}
```

Note: We destructured the `pixel` argument into `{ column, row, frame }` just to keep things tidy.

This step adds a third part to the question asking about which _frame_ the current pixel is in. The question "_Is my frame number even?_" translates to the expression `frame % 2 == 0` in the `if` statement. The frame number increases as time passes, counting up one by one. While the frame number is even, you'll see a green pixel in the position given by `row == 2 && column == 5`. The passage of time causes the green pixel to blink on and off.

<small>[Try this code]()</small>

---

At this point we've covered all three dimensions available to use in the `colorize` function: Two dimensions in space (given by `row`, `column`) and one in time (given by `frame`) .

---

## 5. A green dot moving across a blue square

![A blue square](./example-1-5-moving-dot.gif)

Here each pixel says to itself, _"If both my column and row numbers are equal to my frame number, I should be green. If not, make me blue_". This logic causes the green pixel to trace a diagonal line as the frame number increases over time.

```js
function colorize({ column, row, frame }) {
  if (column == frame && row == frame) {
    return { green: 1 };
  } else {
    return { blue: 1 };
  }
}
```

<small>[Try this code]()</small>
