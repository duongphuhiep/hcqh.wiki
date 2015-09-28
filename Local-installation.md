Require: [nodejs](https://nodejs.org/)

```
npm install
bower install
gulp            #build dist/* and open browser which auto-refresh for each changes in the dist/* 
gulp watch      ##listen for files change to rebuilt the dist/* 
```

* Website contents is configured in the `content` folder by Cô Chú
* The `backend` folder hosts the future PHP API service

## Gulp task
`gulp watch` command will watch file changes during the developement, foreach changes:
* it will compile riot tags in `/app` to `/gen`
  * you can do it manually with `gulp bundle:tag`
* then use `browserify` discovers from `app/main.js` and bundle all applicatif modules to `dist/main.js`
* then minify it `/dist/main.min.js`
  * you can manually compile `/dist/main*.js` with `gulp bundle`
* then `live-server` will see changes in `/dist` and ask to browser to refresh the local web page `localhost:8080`

# Backend PHP on local

On Windows, install [Uwamp](http://www.uwamp.com/en/)

## Create hard link on Windows

I don't want to move my project folder to the `www` folder of Uwamp. So I create a hard link 

    mklink /J D:\server\UwAmp\www\hcqh D:\dev-js\hcqh
    
* `/J` for folder
* `/H` for folder

## Solve Apache `localhost` cannot connect to GoogleApis

`locahost` cannot connect to `https`, so the command

    $ch = curl_init("https://www.googleapis.com/oauth2/v3/tokeninfo");

won't work on apache `localhost`, though it works on Godaddy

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

## `scandir` returned deleted folder

The backend API implement a `rm` function which delete a file/folder then return a list of the sibling files/folder.

After deleting the folder `foo` with `rmdir("parent/foo")` the function `scandir(parent)` is called to return the list of the sibiling of the `foo` folder but we still see `foo` in this list. `foo` is deleted but `scandir` didn't returned the updated list.

[It might be a Windows problem](http://stackoverflow.com/questions/13078251/php-function-scandir-shows-deleted-directory-when-deleted-directory-was-open-i)

## Handling file upload

Config the `php.ini`
* session.upload_progress.enabled = On
* upload_tmp_dir = D:\server\UwAmp\temp
* upload_max_filesize = 8M
* max_file_uploads = 20

Dev
* [Client uses XHR2](http://www.html5rocks.com/en/tutorials/file/xhr2/)
* Server uses $_POST and $_FILES

