# Use case

Administration application uses this Admin API to manage the server [Database].

# Client needs

## List the blog posts

### Request
* `admin.php`
* `POST`
* `{'action': 'ls', 'path': 'content/blog'}`

### Expectation
Server returns the list of `postId` (return the `ls content/blog` on server)

### Response 
* `application/json`
* `[ "2015-05-16 Nunquam locus", "2015-05-15 Nunquam locus medicina"... ]`

## List the post items of a blog post

### Request
* `admin.php`
* `POST`
* `{'action': 'ls', 'path': 'content/blog/2015-05-15 Nunquam locus medicina'}`

### Expectation
Server returns the list of all post item in the post folder (return the `ls content/blog/2015-05-15 Nunquam locus medicina` on server)

### Response 
* application/json
* `[ "vi.md", "fr.md", "image1.png", "image2.jpg"... ]`

## Rename a post or an item

### Request
* `admin.php`
* `POST`
* `{'action': 'ren',  
    'path': 'content/blog/2015-05-15 Nunquam locus medicina',  
    'newname': '2015-05-15 Nunquam medicina'  
    'admintoken': '148654374898766572' 
}`

### Expectation
* Server check the `admintoken` validity
* if the `admintoken` is ok
  * rename the file/folder of `path` with `newname`
  * return `ls` of the parent folder, so the client will refresh itself to see the element with the new name.
* if the `admintoken` is not valid
  * return `401 Unauthorize operation`

### Response 
* `application/json, 200`
* `[ "2015-05-16 Nunquam locus", "2015-05-15 Nunquam medicina"... ]`
or 
* `application/json, 401`
* `{ result: Unauthorize operation}`

## Remove a post or an item

### Request
* `admin.php`
* `POST`
* `{'action': 'rm',  
    'path': 'content/blog/2015-05-15 Nunquam locus medicina',  
    'admintoken': '148654374898766572' }`

### Expectation
* Server check the `admintoken` validity
* if the `admintoken` is ok
  * remove the file/folder of `path`
  * return `ls` of the parent folder, so the client will refresh itself to see the element is removed.
* if the `admintoken` is not valid
  * return `401 Unauthorize operation`

### Response 
* `application/json, 200`
* `[ "2015-05-16 Nunquam locus", ... ]`
or 
* application/json, 401
* `{ result: Unauthorize operation }`

## list/remove/upload images to various folders

* `content/blog/*/` (post folders )
* `content/member/`
* `content/home/banner`

## edit some text files on server

* `content/blog/*/*.md`
* `content/member/config.txt`
* `home/banner/config.txt`

# Admin API Specs

deduire from the above client needs

[Database]: https://github.com/duongphuhiep/hcqh/wiki/Database