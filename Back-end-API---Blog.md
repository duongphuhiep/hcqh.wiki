# Use case

We need to render the collection of the blog post: ie: http://hopcaquehuong.org/v3/#blog

# Language fallback Rule

On both frontend and backend, if the language request is not found, it must to fallback to `vi`

# Server Side API

## Post collection 

A request to 
  `backend/blog.php?page=1&lang=fr`

returns the extraction of the first 10 blog posts in the chronological order

```
{
  "page": 1,
  "totalpages": 7,
  "totalposts": 125
  "lang":"fr", /*lang from the request*/
  "posts": 
  [
    {
      "publish": "2015-08-19", 
      "name": "Tap hoc Markdown",
      "title": "Tập học viết Markdown",
      "author": "Hiệp"
      "lang":"fr",   /* actual language of the post*/
      ...            /* other metadata found in the header of "fr.md" */
      "excerpt": "First 200 characters of the blog post stripped markdown format"
    },
    {
      "publish": "2015-08-18", 
      "name": "Lorem ipsum dolor sit ",
      "title": "Lorem ipsum dolor sit amet, consectetuer adipiscing",
      "author": "Tich Ky"
      "lang":"vi",   /* fallback to "vi" because "fr.md" not found */
      ...            /* other metadata found in the header of "vi.md" */
      "excerpt": "Lorem ipsum dolor sit amet, consectetuer"
    }
    ...
  ]
}
```

And so on with `?page=2`, `?page=3`..

Example:

A request to  
  `backend/blog.php?page=1&lang=fr`
The back-end API will
* `ls /content/blog` (cf. [Database]) all the folders whose name is a valid `postId`, and ignore other meaningless folder.
* parse the `fr.md` in the first 10 folders or fallback to `vi.md` (if the `fr.md` is not found in the post folder)
  * post folders which do not contains `vi.md` are considered meaningless
* for each `*.md` (either `fr.md` or `vi.md`) file 
  * it must to compute the "excerpt" text by reading the first 200 characters and stripping the markdown format (convert markdown format to text plain) 
  * parse the [header][meta-data]: 
    * compute the actual `lang` [meta-data]. if the `lang` [meta-data] is not present in the header, so it is the file name (without the `md` extension of course)
    * parse other `key: value` [meta-data]
* construct and return the json

## Recent post (No need for now)

A request to 

  `backend/recentpost.php&lang=fr`

returns the title (and publish date) of the 20 last recent posts in the chronological order 

 ```
{
  "page": 1,
  "totalpages": 7,
  "totalposts": 125
  "lang":"fr", /*lang from the request*/
  "posts": 
  [
    {
      "publish": "2015-08-19", 
      "name": "Tap hoc Markdown",
      "title": "Tập học viết Markdown",
      "author": "Hiệp"
      "lang":"fr",   /*lang of the post*/
      ...            /* other metadata found in the header of "fr.md" */
      "excerpt": "First 200 characters of the blog post"
    },
    {
      "publish": "2015-08-18", 
      "name": "Lorem ipsum dolor sit ",
      "title": "Lorem ipsum dolor sit amet, consectetuer adipiscing",
      "author": "Tich Ky"
      "lang":"vi",   /* fallback to "vi" because "fr.md" not found */
      ...            /* other metadata found in the header of "vi.md" */
      "excerpt": "Lorem ipsum dolor sit amet, consectetuer"
    }
    ...
  ]
}
```

## Search (No need for now)

A request to 

  `backend/search.php&s=Choisy%20le%20roi&page=1&lang=fr`

returns the 20 first extraction of the post which contains `Choisy le roi` in french (same format as `blog.php`)

[meta-data]: https://github.com/duongphuhiep/hcqh/wiki/Database#post-header---meta-data
[Database]: https://github.com/duongphuhiep/hcqh/wiki/Database