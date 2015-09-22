# Use case

Administration application uses this Admin API to manage the server database.

# Client needs

## List the blog posts

Request
* `admin.php`
* `POST`
* `{'action': 'ls', 'folder': 'content/blog'}`

Response 
* application/json
* `[ "2015-05-16 Nunquam locus", "2015-05-15 Nunquam locus medicina"... ]`

## List the post items of a blog post

Request
* `admin.php`
* `POST`
* `{'action': 'ls', 'folder': 'content/blog/2015-05-15 Nunquam locus medicina'}`

Response 
* application/json
* `[ "vi.md", "fr.md", "image1.png", "image2.jpg"... ]`

## Rename a post or an item

Request
* `admin.php`
* `POST`
* `{'action': 'ren',  
    'item': 'content/blog/2015-05-15 Nunquam locus medicina',  
    'newname': '2015-05-15 Nunquam medicina'  
    'admintoken': '148654374898766572' }`

Response 
* `application/json, 200`
* `{ result: OK}`
or 
* `application/json, 401`
* `{ result: Unauthorize operation}`

## Remove a post or an item

Request
* `admin.php`
* `POST`
* `{'action': 'rm',  
    'item': 'content/blog/2015-05-15 Nunquam locus medicina',  
    'admintoken': '148654374898766572' }`

Response 
* `application/json, 200`
* `{ result: OK}`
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

