First create the file `client/app.less`. This is the main file that will `@import` all other `.less` files you need in your app. I recommend adding the following CSS so you can visually see when it all works:

```css
body { background: orange; }
```

Next, install [node-less-endpoint](https://github.com/mindeavor/node-less-endpoint):

```
$ npm install node-less-endpoint --save
```

and add the following to your `server/index.js`, **before the catch-all route**:

```javascript
var LESS = require('node-less-endpoint');
app.get('/css/app-bundle.css',
  LESS.serve('./client/app.less'));
```

Lastly, add a `<link>` tag to your `client/public/index.html` page:

```html
<head>
  <title>My App</title>
  <link rel="stylesheet" href="/css/app-bundle.css"/>
</head>
```