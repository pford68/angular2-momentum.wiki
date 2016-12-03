In short, you rely on source maps.  But let TypeScript create the source maps for you.  Using, say, `gulp-sourcemaps`, interferes with the ability to use TypeScript sources in the browser debugger.

In the case of Browserify/Tsify, when you set the Browserify debug option to `true`, TypeScript (Tsify) will produce source maps for you.

## References
* https://code.tutsplus.com/tutorials/javascript-debugging-using-cross-browser-source-maps--cms-24430
* [SitePoint Introduction to SourceMaps](https://www.html5rocks.com/en/tutorials/developertools/sourcemaps/?WT.mc_id=14124-DEV-tuts-article15)