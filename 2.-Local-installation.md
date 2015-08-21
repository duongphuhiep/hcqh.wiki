Require: [nodejs](https://nodejs.org/)
```
npm install
bower install
gulp            #build and watch file changes (npm install gulp -g) 
live-server     #open browser, and auto-refresh to view website (npm install live-server -g) 
```

`gulp` command will watch file changes during the developement, foreach changes:
* it will compile riot tags in `/app` to `/gen`
* then combine *.js from `/lib`, `/gen`, '/app' to `/dist/app.js` in this respective order
* and minify it `/dist/app.min.js`
* `live-server` detects changes and tell the browser to refresh the page `localhost:8080`
