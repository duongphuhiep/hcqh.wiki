The Hop ca Que-Huong website project comprehends 3 applications (2 front-end applications and 1 backend service):
 
 * The "Website" (or Main application) is a Single Web page Application (SPA). 
 * The "Admin" application is also a SPA, it helps to manage website content and configuration.
 * The "Backend" application service provides Restful APIs to access and manipulate the [database]

**Notes**
* All documentation in vietnamese is User Guide for our Administrators who do not understand english, and do not have programming knowledge. 
* All english documentation is for Developer

# Status

Not finished

* A quick glance to the website: http://hopcaquehuong.org/v3.1  
  The most [critical backend API](https://github.com/duongphuhiep/hcqh/wiki/Back-end-API---Blog) is not yet implemented, and I did not deploy the fake backend so the blog engine won't work 

* A quick glance to the Admin app: http://hopcaquehuong.org/v3.1/admin  
  This application is fully functional. If you are not administrator, you can still connect to the interface and you will be in read-only mode.

# Framework and library
  
I chose to implement as much complexity as possible on the Front-end (Website & Admin) so that the "Backend" stays as stupid and minimal as possible. Normally, the 2 front-end applications should use the same stack framework / library. However I want to to experience different technique to develop SPA, so the "Website" and "Admin" are based on 2 different frameworks. 
     
## Website application's library stack
 
 * Base on [jquery] / [bootstrap], try to keep the default bootstrap style as much as possible so that we can switch between many available bootstrap themes later.
 * Try to use [CDN](http://htmlcheats.com/cdn-2/6-reasons-use-cdn/) whenever possible, but to be consider later 
    * It is debatable, I might choose some reliable CDN for the big scripts and switch other to local. It is easy to migrate anyway.
    * For the moment, I use CDN to load the most heavy script and css: `bootstrap`, `jquery`, `commonmarkjs`, `momentjs`.
 * Use [browserify](http://browserify.org/) for modularization and bundling
 * [riotjs] for templating (ref. [`app/*.tag`](app)) + [RiotControl](https://github.com/jimsparkman/RiotControl) for global events handling.
 * [i18next](http://i18next.com/) for internationalization
 * [commonmarkjs](https://github.com/jgm/commonmark.js) to render Markdown data
 * [sinonjs](http://sinonjs.org/docs/#server) to fake ajax request (in order to simulate the backend API)
 * [lodash.debounce](https://lodash.com/docs#debounce)
 * [momentjs](http://momentjs.com/) - format date

The website should be small and fast, [riotjs] is very slim but [bootstrap] and [jquery] are both heavy. However I'm not interested in design art-work, a traditional [bootstrap] website is enough. CDN will help to load heavy weight script/css.

## Admin application's library stack

 * [Polymer] based application 
 * Use [Google Sign-In](https://developers.google.com/identity/) for authorization
 * Use other polymer tools eg: [Polybuild](https://github.com/PolymerLabs/polybuild) for packaging
 
This admin application is rich in user interaction, it should be functional and make user feel like using a desktop software. It needs to work well **only on Google Chrome**. [Polymer] is heavy but got the job done. The graphic is aweful, but functional.

## Back-end
 
 * PHP, no library 

We have no other choice, the production server (GoDaddy) is PHP. All the logic is implement on the frontend. The backend only do a minimum jobs which cannot be done by front-end. (save/upload file on server, list files in folder...). All the write-operation on the server-side can only be performed in the database (the `content` folder) by `authorized` users.

Se also:

 * [The backend API service specs for Website](https://github.com/duongphuhiep/hcqh/wiki/Back-end-API---Blog)
 * [The backend API service specs for Admin](https://github.com/duongphuhiep/hcqh/wiki/Back-end-API-Admin)
  
# Project Structure

The 3 applications in this project are separated, and used different library stack, so it is better to separate them into 3 independent projects. However, the 3 applications are quite simple, I want to try how far it could get to manage them all together in one place. It's quite messy, but acceptable. I managed to [build, test, deploy](https://github.com/duongphuhiep/hcqh/wiki/Local-installation) these 3 application easily thanks to [Gulp](http://gulpjs.com/).. 

 * The [`content`](https://github.com/duongphuhiep/hcqh/tree/master/content) is the [database]
 * The [`admin`](https://github.com/duongphuhiep/hcqh/tree/master/admin) contains codes of the Admin application ([Polymer](https://www.polymer-project.org/1.0/) based application)
 * The [`backend`](https://github.com/duongphuhiep/hcqh/tree/master/backend) contains codes of the Backend service in PHP
 * [`app`](https://github.com/duongphuhiep/hcqh/tree/master/app), [`lib`](https://github.com/duongphuhiep/hcqh/tree/master/lib), [`index.html`](https://github.com/duongphuhiep/hcqh/tree/master/index.html) is codes of the Website application
 * The [`backend_mock`](https://github.com/duongphuhiep/hcqh/tree/master/backend_mock) is used by both the Admin and the Website application, it used [sinonjs](http://sinonjs.org/docs/#server) to stub ajax request and fake the response. 
     * The Website can work without real backend. 
     * The Admin app cannot work with fake backend because I did not fully mock the Admin API Service (it is possible)
 
[database]: https://github.com/duongphuhiep/hcqh/wiki/Database
[riotjs]: http://riotjs.com/
[jquery]: http://jquery.com/
[bootstrap]: http://getbootstrap.com/
[Polymer]: https://www.polymer-project.org/1.0/