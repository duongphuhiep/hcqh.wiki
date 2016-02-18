
After `git clone`

# Prerequisites

    npm install -g bower         # install package manager globally
    npm install -g gulp          # install build tools globally
    npm install -g polybuild     # tools to build and bundle admin app
    npm install -g webpack       # tools to build and bundle website app

# Build the Website    
    cd hcqh                      # Go to the project folder
    gulp                         # build the website

It will generate `_dist` and `_prod` folders:

 * `_prod` will be deployed on Godaddy. Nothing out-side of the `_prod` folder should be on production
 * `_dist` is used for local test

# Run the Website on localhost

## Run on a static http server:

    cd hcqh                      # Go to the project folder
    npm install -g live-server   # install a static http server globally
    live-server                  # run a static http server, automatically open Chrome at localhost:8080

Static http server cannot execute PHP scripts so
- Admin app won't work
- Blog section won't work

## Run on [LAMP]/[UWAMP] - recommended

 * Deploy the project folder (`hcqh`) to the `www` or `htdocs` folder of your [LAMP]/[UWAMP] instance.
 * Navigate to `http://localhost/hcqh` and `http://localhost/hcqh/admin` to test the applications.

Both the Admin and Website app should work.

 * You should not change the folder name `hcqh`
 * In [LAMP]/[UWAMP] `hcqh` must to be direct-child of your `www` or `htdocs` folder

**Developers are recommended to read through all documentation** so that they could dev with ease. Here we go!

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


[`live-server`]: https://www.npmjs.com/package/live-server
[`bower`]: http://bower.io/
[`gulp`]: http://gulpjs.com/
[LAMP]: http://lamphowto.com/ 
[UWAMP]: http://www.uwamp.com/en/
[FakeBackend]: https://github.com/duongphuhiep/hcqh/blob/master/app/main.js#L8
[sinon.js]: http://sinonjs.org/docs/#server
[Home]: https://github.com/duongphuhiep/hcqh/wiki