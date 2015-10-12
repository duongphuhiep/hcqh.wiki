# Use case

Administration application uses this Admin API to manage the server [Database].

# Client needs

## 1) List the blog posts

### Request
* `admin.php`
* `POST`
* `{'action': 'ls', 'path': 'content/blog'}`

### Expectation
Server returns the list of `postId` (return the `ls content/blog` on server)

### Response 
* `application/json`
* `[ "2015-05-16 Nunquam locus", "2015-05-15 Nunquam locus medicina"... ]`

## 2) List the post items of a blog post

### Request
* `admin.php`
* `POST`
* `{'action': 'ls', 'path': 'content/blog/2015-05-15 Nunquam locus medicina'}`

### Expectation
Server returns the list of all post item in the post folder (return the `ls content/blog/2015-05-15 Nunquam locus medicina` on server)

### Response 
* application/json
* `[ "vi.md", "fr.md", "image1.png", "image2.jpg"... ]`

## 3) Rename a post or an item

### Request
* `admin.php`
* `POST`
* `{'action': 'ren',  
    'parentPath': 'content/blog/',  
    'currentName': '2015-05-15 Nunquam locus medicina'
    'newName': '2015-05-15 Nunquam medicina'  
    'adminToken': '148654374898766572' 
}`

### Expectation
* Server check the `adminToken` validity
* if the `adminToken` is ok
  * rename the file/folder of `currentName` with `newName` in the `parentPath`
  * return `ls` of the `parentPath`, so the client will refresh itself to see the element with the new name.
* if the `adminToken` is not valid
  * return `401 Unauthorize operation`

### Response 
* `application/json, 200`
* `[ "2015-05-16 Nunquam locus", "2015-05-15 Nunquam medicina"... ]`
or 
* `application/json, 401`
* `{ result: Unauthorize operation}`

## 4) Remove a post or an item

### Request
* `admin.php`
* `POST`
* `{'action': 'rm',  
    'parentPath': 'content/blog/',  
    'itemName': '2015-05-15 Nunquam locus medicina'
    'adminToken': '148654374898766572' }`

### Expectation
* Server check the `adminToken` validity
* if the `adminToken` is ok
  * remove the file/folder of `path`
  * return `ls` of the parent folder, so the client will refresh itself to see the element is removed.
* if the `adminToken` is not valid
  * return `401 Unauthorize operation`

### Response 
* `application/json, 200`
* `[ "2015-05-16 Nunquam locus", ... ]`
or 
* application/json, 401
* `{ result: Unauthorize operation }`

## 5) List/remove/upload images to various folders

* `content/blog/*/` (post folders )
* `content/member/`
* `content/home/banner`

## 6) Create text files on server

Administrator can copy `vi.md` to create files `content/blog/*/[en|fr].md` from 

### Request
* `admin.php`
* `POST`
* `{'action': 'cp'
    'parentPath': 'content/blog/2015-05-15 Nunquam locus medicina',  
    'srcFileName': 'vi.md'
    'destFileName': 'fr.md',  
    'adminToken': '148654374898766572' }`

### Expectation
* Server check the `adminToken` validity
* if the `adminToken` is ok
  * create a new file with the initial `content` in the `parentPath`
  * Send `409 Conflict` response if the file already exist
  * return `ls parentPath`
* if the `adminToken` is not valid
  * return `401 Unauthorize operation`

### Response 
* application/json
* `[ "vi.md", "fr.md", "image1.png", "image2.jpg"... ]`
or 
* application/text, 401
or
* application/text, 409

## 7) Edit some text files on server

* `content/blog/*/*.md`
* `content/member/config.txt`
* `home/banner/config.txt`

### Request
* `admin.php`
* `POST`
* `{'action': 'save'
    'filePath': 'content/blog/2015-05-15 Nunquam locus medicina/vi.md',  
    'newContent': 'Đây là nội dung file text cần lưu',  
    'adminToken': '148654374898766572' }`

### Expectation
* Server check the `adminToken` validity
* if the `adminToken` is ok
  * save the `newContent` in the `filePath`
  * re-open `filePath` and reload the content inside, and return as text
* if the `adminToken` is not valid
  * return `401 Unauthorize operation`

### Response 
* `text/plain, 200`
* `'Đây là nội dung file text cần lưu'`
or 
* application/json, 401
* `{ result: Unauthorize operation }`

## 8) Create new Post

### Request
* `admin.php`
* `POST`
* `{'action': 'newpost'
    'postName': 'Nunquam locus medicina',  
    'adminToken': '148654374898766572' }`

### Expectation
* Server check the `adminToken` validity
* if the `adminToken` is ok
  * compute the `$postId` = `PublishDate` (now) + `postName` (eg: `2015-05-15 Nunquam locus medicina`)
  * create new post folder with the `postId` in `content/blog/`
  * create a default file `vi.md` with header (`content/blog/2015-05-15 Nunquam locus medicina/vi.md`)
```
   <!--
   title: postName
   author: Administrator Name
   --> 
```
  * return list of all the postId and the new created `postId`
* if the `adminToken` is not valid
  * return `401 Unauthorize operation`

### Response 
* `application/json, 200`
* `{newPostId: '2015-05-15 Nunquam locus medicina', 
    allPostIds:[2015-05-14 foo, 2015-05-15 Nunquam locus medicina,..]}`
or 
* text/plain, 401

## 9) Resize image

### Request
* `admin.php`
* `POST`
* `{'action': 'resize'
    'parentFolder': '/hcqh/content/members/',  
    'imageName': 'hiep.jpg',
    'newWidth': 'width',
    'newHeight': 'height',
    'adminToken': '148654374898766572' }`

### Expectation
* Server check the `adminToken` validity
* if the `adminToken` is ok
  * resize the image /hcqh/content/members/hiep.jpg to /hcqh/content/members/hiep_resized.jpg
  * return `ls` of the parent folder
* if the `adminToken` is not valid
  * return `401 Unauthorize operation`

### Response 
* `application/json, 200`
* `['hiep.jpg', 'nga.png', 'dat.jpg']
or 
* text/plain, 401

## 10) Switch between theme

Some themes from [bootswatch.com](https://bootswatch.com/) are compatibles with the website and avaiables on CDN as well. Client wants to switch between these themes. 

Most themes uses [the navbar-inverse`](http://getbootstrap.com/components/#navbar-inverted). But some themes (for example: the `slate` theme) requires the normal navbar. So we must to be able to switch beetween the normal navbar and [the navbar-inverse`](http://getbootstrap.com/components/#navbar-inverted)

### Request
* `admin.php`
* `POST`
* `{'action': 'settheme'
    'themeUrl': '<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/slate/bootstrap.min.css">',  
    'inverseNavBar': 'false',
    'adminToken': '148654374898766572' }`

### Expectation
* Server check the `adminToken` validity
* if the `adminToken` is ok
  * inject theme Url to the header of [`index.html`](https://github.com/duongphuhiep/hcqh/blob/master/index.html#L8)
  * inject the `navbar-inverse` value to [this line in `main.js`](https://github.com/duongphuhiep/hcqh/blob/master/app/navbar-search.tag#L6)
* if the `adminToken` is not valid
  * return `401 Unauthorize operation`

### Response 
* `application/json, 200`
or 
* text/plain, 401


# Admin API Specs

deduire from the above client needs

  * Use XHR with XHR Body for the following operation
    * Listing (`ls`)
    * Deleting (`rm`)
    * Renaming (`rn`)
    * Creating ('create')
    * Editing text file ('save')
  * Use [XHR2 with FormData for uploading](http://www.html5rocks.com/en/tutorials/file/xhr2/) operation
    * Upload request is a `POST` request, and must to have the following parameters 
      * `adminToken` - so that the server use it to authentify user
      * `serverFolder` - where the file will be upload in the server

[Database]: https://github.com/duongphuhiep/hcqh/wiki/Database