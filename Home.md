The website tends to be a Single Page application

* Front-end
 * Base on [jquery](http://jquery.com/) / [bootstrap](http://getbootstrap.com/), try to keep the default bootstrap style as much as possible
 * [riotjs](http://riotjs.com/) for templating (ref. `app/*.rtg`)
 * [i18next](http://i18next.com/) for internationalization
 * [commonmarkjs](https://github.com/jgm/commonmark.js) to render Markdown data
 * [sinonjs](http://sinonjs.org/docs/#server) to fake ajax request (in order to simulate the backend API)
 * Use [browserify](http://browserify.org/) for modularization and bundling
 * Use of CDN whenever possible (debatable)

* Back-end - provide API to access to database
 * PHP 
 * the database is files-based in the `/content` folder, and will be manipulated by Cô Chú 