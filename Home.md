# Hop ca Que-Huong website

The website tends to be a Single Page application

* Front-end
 * Base on [jquery](http://jquery.com/) / [bootstrap](http://getbootstrap.com/), try to keep the default bootstrap style as much as possible
 * [riotjs](http://riotjs.com/) for templating (ref. `app/*.rtg`)
 * [i18next](http://i18next.com/) for internationalization
 * [commonmarkjs](https://github.com/jgm/commonmark.js) to render Markdown data
 * No module loader yet (because the website is still simple)
 * Use of CDN whenever possible

* Back-end - provide API to access to database
 * PHP 
 * the database is files-based in the `/content` folder, and will be manipulated by Cô Chú 

## Local installation  
Require: [nodejs](https://nodejs.org/)
```
npm install
bower install
gulp            #build and watch file changes (npm install gulp -g) 
live-server     #open browser, and auto-refresh to view website (npm install live-server -g) 
```

`gulp` command will watch file changes during the developement, and genearate the application, for each file change in the project:
* it will compile riot tags in `/app` to `/gen`
* then combine *.js from `/lib`, `/gen`, '/app' to `/dist/app.js` in this respective order
* and minify it `/dist/app.min.js`
* `live-server` detects changes and tell the browser to refresh the page `localhost:8080`
