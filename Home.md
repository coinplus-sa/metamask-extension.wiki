Extra steps for removing minification (for google chrome extensions)

- change the gulpfile
```
--------------------------------- gulpfile.js ---------------------------------
index 35c6331e8..45bc1f519 100644
@@ -593,6 +593,7 @@ function bundleTask (opts) {
     }
 
     // Minification
+    /*
     if (opts.minifyBuild) {
       buildStream = buildStream
       .pipe(uglify({
@@ -607,7 +608,7 @@ function bundleTask (opts) {
       buildStream = buildStream
         .pipe(sourcemaps.write(opts.sourceMapDir))
     }
-
+*/
     // write completed bundles
     opts.destinations.forEach((dest) => {
       buildStream = buildStream.pipe(gulp.dest(dest))

```
- browserify adds a bit of minification as well. After have all the dependencies, change the following file

    rm metamask-extension/node_modules/browserify/node_modules/browser-pack/_prelude.js
    ln -s metamask-extension/node_modules/browserify/node_modules/browser-pack/prelude.js metamask-extension/node_modules/browserify/node_modules/browser-pack/_prelude.js