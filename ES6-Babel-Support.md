To add ES6 / Babel support for your browser JavaScript, first install babelify:

```javascript
$ npm install babelify --save
```

then, modify your `server/index.js` to include `babelify` as a transformation:

```javascript
var browserify = require('browserify-middleware')
var babelify = require("babelify")

app.get('/js/app-bundle.js',
  browserify('./client/app.js', {
    transform: [babelify]
  }))
```

To use any babel transforms, simply install them. `babelify` will automatically pick them up using the code written above (unaltered).

For example, if you want to use ES6 + React:

```bash
$ npm install --save babel-preset-es2015 babel-preset-react
```

and restart your server.