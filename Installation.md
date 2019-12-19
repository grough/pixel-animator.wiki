There are a few different ways to get yourself up and running:

- [Remix the Glitch project](https://glitch.com/edit/#!/remix/pixel-animator)
- [Fork the CodeSandbox template](https://codesandbox.io/s/pixel-animator-starter-od1oy)
- Install with NPM
- Load the script from the web

## Install with NPM

First install the package…

```sh
$ npm install pixel-animator
```

then load the module.

```js
const PixelAnimator = require("pixel-animator");
```

## Load the script from the web

You can load the `pixel-animator.js` file from the web into your own HTML page. The script defines a global variable `PixelAnimator`. You'll need an element like `<div id="root" />` so that the animation has a place to live on the page.

```html
<html>
  <head>
    <script src="https://unpkg.com/pixel-animator/pixel-animator.js"></script>
  </head>
  <body>
    <div id="root"></div>
    <script>
      // Insert a default animation inside div#root
      PixelAnimator({}, document.getElementById("root"));
    </script>
  </body>
</html>
```
