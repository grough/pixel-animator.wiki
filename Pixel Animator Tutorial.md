To start, you'll need an HTML document like the example below and a modern web browser to view it with. You could copy the HTML into your own page, or just [start with a working template](https://glitch.com/edit/#!/pixel-animator-template?path=index.html). For more options, read the [installation](https://github.com/grough/pixel-animator/wiki/Installation) notes.

```html
<html>
  <head>
    <!-- Load the Pixel Animator library -->
    <script src="https://unpkg.com/pixel-animator/main.js"></script>
  </head>
  <body>
    <!-- Add an element to host your animation -->
    <div id="my-animation"></div>
    <script>
      // Connect it all together to render a default animation
      PixelAnimator({}, document.getElementById("my-animation"));
    </script>
  </body>
</html>
```

If it worked, you should see a default animation on your page:

![The default checkerboard animation](./example-default.gif)

We passed two arguments to the `PixelAnimator` function. First is the empty object `{}` which gives us a default animation. Second is an HTML element for the animation to live inside.

We can modify the empty animation object `{}` to render something more interesting.
The rest of this tutorial is about a property on the animation object named `colorize`, which will be assigned a special type of function that decides how to color each pixel in the animation.

## Writing a `colorize` function

To make an animation, you need to write a special kind of function named `colorize`, similar in principle to a [shader](https://thebookofshaders.com/01/). Your `colorize` function's job is to convert a pixel's position in space and time into a [color](https://github.com/grough/pixel-animator/wiki/Using-Color-%F0%9F%8C%88).

The following steps develop a simple example of such a function in five parts, each of which can be viewed and edited at [glitch.com/~pixel-animator-tutorial](https://glitch.com/~pixel-animator-tutorial).

## 1. A purple square

![A purple square](./example-1-1-square.gif)

Here each pixel says "_always color me purple_".

```js
function colorize() {
  return "purple";
}

PixelAnimator({ colorize }, document.getElementById("my-animation"));
```

Note that we added a `colorize` property to the formerly empty animation object `{}` in our call to `PixelAnimator`. Since the `colorize` function returns the same `"purple"` value every time it's called (for every pixel in every frame) all pixels will be colored purple.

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

We can use the `pixel` argument to ask a question about which `row` the current pixel belongs to. The expression `pixel.row == 2` in the `if` statement translates to the question "_am I in the third row?_". The third row belongs to the number `2` because we start counting rows at `0`.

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

This step adds a second part to the question, asking which `column` the pixel is in. Since there's only one pixel that can be in both the second row _and_ the sixth column, we see a single lime pixel. The sixth column belongs to the number `5` because we start counting columns at `0`.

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

This step adds a third part to the question asking about which `frame` the current pixel is in. The expression `frame % 2 == 0` in the `if` statement translates to the question "_Is my frame number even?_". The frame number increases as time passes, counting up one by one, alternating between even and odd numbers. When the animation reaches an even-numbered frame, you'll see a lime pixel in the position given by `row == 2 && column == 5`.
When it reaches an odd-numbered frame, you won't see a lime pixel at all. The ever-increasing frame number causes the lime pixel to blink on and off.

We also destructured the `pixel` argument into `{ column, row, frame }` to keep things tidy.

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

## Beyond `"lime"` and `"purple"`

Pixel Animator lets you express color in a few different ways. Read more on the page about [Using Color](https://github.com/grough/pixel-animator/wiki/Using-Color) page.
