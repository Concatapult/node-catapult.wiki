First install the packages:

    npm install --save react react-dom reactify

Then add to your browser transform in `server/index.js`:

```diff
   routes.get('/app-bundle.js',
-    browserify('./client/app.js'))
+    browserify('./client/app.js', {
+      transform: [ require('reactify') ]
+    }))
```