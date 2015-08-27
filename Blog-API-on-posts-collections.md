#Use case

We need to render the collection of the blog post: ie: http://hopcaquehuong.org/v3/#blog

#Database

![image](https://cloud.githubusercontent.com/assets/1638594/9411005/beef38da-4823-11e5-9671-16ddd1815599.png)

* the `/content` folder holds the content and configuration of every pages
* the `/blog` folder holds all blog posts
* each post is a folder which holds the post content in markdown format and all images of the post
  * The folder name is the `postId` = `publishedDate` + space + `postName` 
    * `publishedDate` format is yyyy-MM-dd (i.e. `2015-08-19`)
    * `postName` (i.e `Tap hoc Mardown`) is optional (can be empty). It is not post title.
  * The post folder **MUST** contain the file `vi.md` which is the post content in Vietnamese. all other files/images are optional. 
  * `en.md` is the content in english, `fr.md` is the content in french..
  * Each `*.md` files contains a header with the `Author` and the post `Title` to display. Example:
```
<!---
Title: Tập học viết Markdown
Author: Hiep
-->

#Sample Markdown Cheat Sheet

This is a sample markdown file to help you write Markdown quickly :)
If you use the fabulous [Sublime Text 2/3 editor][ST] along with the [Markdown Preview plugin][MarkdownPreview], open your ST2 Palette with `CMD+⇧+P` then 
```

#Language fallback Rule

On both frontend and backend, if the language request is not found, it must to fallback to `vi`


#Server Side API

##Post collection 

A request to 
  `backend/blog.php?page=1&lang=fr`

returns the extraction of the first 10 blog posts in the chronological order

```
{
  "page": 1,
  "totalpages": 7,
  "totalposts": 125
  "count": "20",
  "lang":"fr", /*lang from the request*/
  "posts": 
  [
    {
      "publish": "2015-08-19", 
      "name": "Tap hoc Markdown",
      "title": "Tập học viết Markdown",
      "author": "Hiệp"
      "lang":"fr",
      "excerpt": "First 200 characters of the blog post"
    },
    {
      "publish": "2015-08-18", 
      "name": "Lorem ipsum dolor sit ",
      "title": "Lorem ipsum dolor sit amet, consectetuer adipiscing",
      "author": "Tich Ky"
      "lang":"vi",        /* fallback to "vi" because "fr.md" not found */
      "excerpt": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus."
    }
    ...
  ]
}
```

Example:

A request to 
  `backend/blog.php?page=1&lang=fr`

should read the first 10 files `fr.md` (if exists) otherwise it should read `vi.md`

##Recent post

A request to 

  `backend/recentpost.php&lang=fr`

returns the title (and publish date) of the 20 last recent posts in the chronological order 

 ```
{
  "page": 1,
  "totalpages": 7,
  "totalposts": 125
  "count": "20",
  "lang":"fr",      /*lang from the request*/
  "posts":
  [
    {
      "publish": "2015-08-19", 
      "name": "Tap hoc Markdown",
      "title": "Tập học viết Markdown",
      "lang":"vi"    /* fallback to "vi" because "fr.md" not found */
    },
    {
      "publish": "2015-08-18", 
      "name": "Lorem ipsum dolor sit",
      "title": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit."
      "lang":"fr"
    }
    ...
  ]
}
```

##Search

A request to 

  `backend/search.php&s=Choisy%20le%20roi&page=1&lang=fr`

returns the 20 first extraction of the post which contains `Choisy le roi` in french (same format as `blog.php`)