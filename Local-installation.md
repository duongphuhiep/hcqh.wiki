In short (if you have no times to read all this)

Required [nodejs](https://nodejs.org/en/)

After `git clone`. Run the following commands:

    npm install -g bower         # install package manager globally
    npm install -g gulp          # install build tools globally
    npm install -g polybuild     # tools to build and bundle admin app
    npm install -g live-server   # install a server http globally
    
    cd hcqh                      # Go to the project folder
    gulp bundle                  # build the website
    live-server                  # run a http server, automatically open Chrome at localhost:8080

You can play with the website now!

**Developers are recommended to read through all documentation** so that they could dev with ease. Here we go!

# 1) Requirement

* Developers must to install [nodejs](https://nodejs.org/). 
* Install [`bower`] - the browser packages manager
```
    npm install -g bower
```
* Install [`gulp`] to execute build and other tasks later.
```
    npm install -g gulp
```   
* Install [`live-server`], it can quickly create a http server to test the website 
```
    npm install -g live-server
```
* Though [`live-server`] cannot run PHP script, you will have to install [LAMP] \(Linux\) or [UWAMP] \(Windows\) in order to test the website with the PHP backend.

**Notes** 
* [`live-server`] can listen for changes from the sources code, and refresh the website itself, so we can make the code changes and see the changes on browser side by side (see also [Watch](#6-watch)).
* [`live-server`] is used for quick testing the ["Website" application][Home], and not for the ["admin" application][Home].
* If the [fake-backend](#7-disable-fake-backend) is enabled, some PHP request will be handled by [sinon.js], so that the Website can be testable without PHP backend and it will runs ok on [`live-server`]. 
* Using [`live-server`] the address to test the website is often `http://localhost:8080`
* Using [LAMP]/[UWAMP] the address to test the website is often `http://localhost` and you will have to F5 each time you change/re-build the code (see also [Watch](#6-watch)).

# 2) Local package installation 

* Goto the project folder
```
    cd hcqh
```
* Install all the depedencies packages
```
    npm install	    # it will generate the node_modules folder
    bower install   # it will generate the bower_components folder
```
**Important**: After each `git pull` 
* if you see changes in [`package.json`](https://github.com/duongphuhiep/hcqh/blob/master/package.json) you should run `npm install` again.
* if you see changes in [`bower.json`](https://github.com/duongphuhiep/hcqh/blob/master/package.json) you should run `bower install` again.

# 3) Build the Website

In short:
```
    cd hcqh        # go to the project folder
    gulp bundle    # build the website
    live-server    # create a http server, automatically open Chrome at localhost:8080
```

## Explanation

Build a website means to

* concatenate asset (`*.js`, `*.html`, `*.css`) together to reduce network round-trip 
* optimize (minfify) asset size  

[gulpfile.js](https://github.com/duongphuhiep/hcqh/blob/master/gulpfile.js) is programmed with many tasks

* `gulp gen` will compile all riot tag `app/*.tag` to the `_gen` folder, it also move all the applicatif javascript to this folder
* `gulp bundle` uses [`browserify`](http://browserify.org/) to concatenate every javascript together to `_dist/main.js`. After having this file, you can play with the website at `localhost:8080` if you are using [`live-server`] as the above example.
* `gulp prod` will minify `_dist/main.js` to `_prod/_dist/main.js`. You need to run only one command `gulp prod`, it will do the `gulp gen` and `gulp bundle` for you.
* `gulp prod_content` will do a `gulp prod` in plus copy the sample `content` folder to the `_prod` folder so that you can test the website after minifying on the `_prod` folder.

Example
```
    gulp prod_content
    live-server         # create a http server, automatically open Chrome at localhost:8080
```    
`localhost:8080` is the website with the concatenate package `_dist/main.js`. You will have to navigate to `localhost:8080/_prod` in order to test the website using the minify packages.

 
**Important**: The `_prod` foder contains all the needed assets we have to deploy on GoDaddy. Nothing out-side of the `_prod` folder should be on production

# 4) Run website with [LAMP]/[UWAMP]

I don't want to move my project folder to the `www` folder of [UWAMP]. So I created a hard link on Windows:

    mklink /J D:\server\UwAmp\www\hcqh D:\dev-js\hcqh
    
* `/J` for folder
* `/H` for folder

On linux, you have to create a symbolic link.
 
**Important convention**: the website root must to be `/hcqh`. So inside your `www` folder, your hard/symbolic link must to be named as `hcqh` and you will test the website at `http://localhost/hcqh`, otherwise you will have to change other configuration in the code.

# 5) Build the [Admin application][Home]
Prequisite:
```
    npm install -g polybuild     # tools to build and bundle admin app
```

In short:

 * If you want to deploy on GoDaddy:
```
    gulp prod:admin    
```
    then upload the `_prod/admin` folder on GoDaddy

 * if you want to test on local with [LAMP]/[UWAMP]. No need to build anything, just navigate to `localhost/hcqh/admin/`


## Explanation

* `gulp gen:admin` will concatenate and minify everything to the `_gen/admin` folder, it will create 2 files: `_gen/admin/index.build.html` and `_gen/admin/index.build.js`, then
it will rename `_gen/admin/index.build.html` to `_prod/admin/index.html`
* `gulp prod:admin` will call `gulp gen:admin` then move the `_gen/admin/index.build.js` to  `_prod/admin/index.build.js` at the same time replace the rootFolder to adapt to the configuration of the actual GoDadday
* `gulp prod:admin:local` is similar to `gulp prod:admin` but it adap the rootFolder to the configuration of the actual local website

**Bug** if you have to generate the prod package with `gulp prod:admin`, you will have to run `gulp prod:admin` 2 times. Or manually run `gulp gen:admin` before `gulp prod:admin`. [See Bug here](https://github.com/PolymerLabs/polybuild/issues/10)

**Important**: The `_prod` foder contains all the needed assets we have to deploy on GoDaddy. Nothing out-side of the `_prod` folder should be on production

## [LAMP]/[UWAMP] - Solve Apache `localhost` cannot connect to GoogleApis

`locahost` cannot connect to `https`, so the command

    $ch = curl_init("https://www.googleapis.com/oauth2/v3/tokeninfo");

won't work on apache `localhost`, though it works on Godaddy. 

So to make it work on the `localhost`:

### Method 1: 

    $ch = curl_init("https://www.googleapis.com/oauth2/v3/tokeninfo");
    curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
    curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);

Not good because we have to change the production code

### Method 2: edit `php.ini` 

    curl.cainfo = D:\server\UwAmp\cacert.pem

* `cacert.pem` is downloaded [from here](https://codeload.github.com/VersatilityWerks/5719158/zip/master)  (thanks [stackoverflow](http://stackoverflow.com/a/32006387/347051))
* on my machine the `php.ini` is `D:\server\UwAmp\bin\php\php-5.x.x\php_uwamp.ini`

## [UWAMP] issue - `scandir` returned deleted folder

The backend API implement a `rm` function which delete a file/folder then return a list of the sibling files/folder.

After deleting the folder `foo` with `rmdir("parent/foo")` the function `scandir(parent)` is called to return the list of the sibiling of the `foo` folder but we still see `foo` in this list. `foo` is deleted but `scandir` didn't returned the updated list.

[It might be a Windows problem](http://stackoverflow.com/questions/13078251/php-function-scandir-shows-deleted-directory-when-deleted-directory-was-open-i)

## [LAMP]/[UWAMP] - Handling file upload

Config the `php.ini`
* session.upload_progress.enabled = On
* upload_tmp_dir = D:\server\UwAmp\temp
* upload_max_filesize = 8M
* max_file_uploads = 20

Dev
* [Client uses XHR2](http://www.html5rocks.com/en/tutorials/file/xhr2/)
* Server uses $_POST and $_FILES

# 6) Watch

During the developement of the [**Website**][Home], lauch and keep it running 
```
    gulp watch    # you can test only the concatenate package
```
 or
```
    gulp watch_prod    # if you want to test also the minify package
```

  It will listen to changes in your sources files and make build for you. Navigate to
 
  * `localhost/hcqh` to test the website with the concatenate package `_dist/main.js`.
  * `localhost/hcqh/_prod` to test the website using the minify package `_prod/_dist/main.js`

(You can alsoe use [`live-server`] to play with the [**Website** app][Home])

During the developement of the [**Admin**][Home], lauch and keep it running
```
    gulp watch:admin   #no need if you test the app directly from the source files
```
it will listen to changes in your sources files and make build for the [**Admin** application][Home]. Navigate to
                                                                                               
  * `http://localhost/hcqh/admin` to test the app directly from source files.
  * `http://localhost/hcqh/_prod/admin` to test the app using the minify packages.

(You always must to use [LAMP]/[UWAMP] to play with the [Admin app][Home])

# 7) Disable fake backend

The [**Website** application][Home] can work without a real PHP backend. The module backend_mock can capturing request to the PHP backend and fake the response. In order to disable the fake backend:

* Comment [this line][FakeBackend]
* Rebuild the Website: `gulp bundle`
* Test it with [LAMP]/[UWAMP]: `http://localhost/hcqh` it will call the real PHP backend this time

Note: The [above line][FakeBackend] will be removed while compiling to the `_prod` package, `gulp` will do it for you.



[`live-server`]: https://www.npmjs.com/package/live-server
[`bower`]: http://bower.io/
[`gulp`]: http://gulpjs.com/
[LAMP]: http://lamphowto.com/ 
[UWAMP]: http://www.uwamp.com/en/
[FakeBackend]: https://github.com/duongphuhiep/hcqh/blob/master/app/main.js#L8
[sinon.js]: http://sinonjs.org/docs/#server
[Home]: https://github.com/duongphuhiep/hcqh/wiki