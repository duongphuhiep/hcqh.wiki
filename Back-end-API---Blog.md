# Use case

We need to render the collection of the blog post.

# Language fallback Rule

On both frontend and backend, if the language request is not found, it must to fallback to `vi`

# Server Side API

## Post collection 

A request to 
  `backend/blog.php?page=1&lang=fr`

returns the extraction of the first 10 blog posts in the chronological order (from the newer to older posts)

```
{
  "page": 1,
  "totalpages": 7,
  "totalposts": 125
  "lang":"fr", /*lang from the request*/
  "posts": 
  [
    {
      "index": "1",  
      "publish": "2015-08-19", 
      "name": "Tap hoc Markdown",
      "title": "Tập học viết Markdown",
      "author": "Hiệp"
      "lang":"fr",   /* actual language of the post*/
      ...            /* other metadata found in the header of "fr.md" */
      "excerpt": "First 200 characters of the blog post stripped markdown format"
    },
    {
      "index": "2",  
      "publish": "2015-08-18", 
      "name": "Lorem ipsum dolor sit ",
      "title": "Lorem ipsum dolor sit amet, consectetuer adipiscing",
      "author": "Tich Ky",
      "status": "completed",
      "lang":"vi",   /* fallback to "vi" because "fr.md" not found */
      "other": "some other meta-data",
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

The service will
* `ls /content/blog` (cf. [Database]) all the folders whose name is a [**valid** `postId`][postId], and ignore other **invalid** folders.
* Parse the `fr.md` in the first 10 folders* or fallback to `vi.md` (if the `fr.md` is not found in the post folder)
  * post folders which do not contains `vi.md` are considered **invalid**
* For each `*.md` (either `fr.md` or `vi.md`) file 
  * Parse the [header][meta-data]: 
    * check the [`status` meta-data]
      * If it is not present in the header, so the post is **valid**. 
      * If it is present but the value is NOT `completed` so this post is **invalid**.    
    * compute the actual language of the post. If the [`lang` meta-data] is not present, so the actual language is the file name (without the `md` extension)
    * parse other `key: value` [meta-data] **all meta-data must present** in the result
  * Compute the "excerpt" text by reading the first 200 characters and stripping the markdown format (convert markdown format to text plain) 
* construct and return the json

Note: * This pseudo-algorithm only help to understand the requirement. In the first 10 folder, we might have only 1 **valid** post. The service must to "find out" and return 10 **valid** posts. 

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
      "index": "1",  
      "publish": "2015-08-19", 
      "name": "Tap hoc Markdown",
      "title": "Tập học viết Markdown",
      "author": "Hiệp"
      "lang":"fr",   /* actual language of the post */
      ...            /* other metadata found in the header of "fr.md" */
      "excerpt": "First 200 characters of the blog post"
    },
    {
      "index": "2",  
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

[postId]: https://github.com/duongphuhiep/hcqh/wiki/Database#post-folder
[`status` meta-data]: https://github.com/duongphuhiep/hcqh/wiki/Database#status-meta-data
[`lang` meta-data]: https://github.com/duongphuhiep/hcqh/wiki/Database#lang-meta-data
[meta-data]: https://github.com/duongphuhiep/hcqh/wiki/Database#post-header---meta-data
[Database]: https://github.com/duongphuhiep/hcqh/wiki/Database