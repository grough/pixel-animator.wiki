The quickest way to get started is to use a template from [Glitch](https://glitch.com/edit/#!/remix/pixel-animator) or [CodePen](https://codepen.io/grough/pen/JjdoYoa?editors=1000). If you want to make your own web page or install the Node.js module, read on.

## Load the script from the web

You can load the `pixel-animator.js` file from the web into your own HTML page. The script defines a global variable `PixelAnimator`. You'll need an element like `<div id="my-animation" />` so that the animation has a place to live on the page.

```html
<html>
  <head>
    <script src="https://unpkg.com/pixel-animator/main.js"></script>
  </head>
  <body>
    <div id="my-animation"></div>
    <script>
      // Insert a default animation inside div#my-animation
      PixelAnimator({}, document.getElementById("my-animation"));
    </script>
  </body>
</html>
```

## Install with NPM

First install the package…

```sh
$ npm install pixel-animator
```

then load the module.

```js
const PixelAnimator = require("pixel-animator");
```

Want to render you animation somewhere other than a web browser? Check out the notes on [alternative rendering](https://github.com/grough/pixel-animator/wiki/Alternative-Rendering).
